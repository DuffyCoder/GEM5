# ABTB tag 比对地址来源修正方案

## 背景

在当前实现中，Ahead BTB（ABTB）采用“前窥流水”的访问时序：
- 上一拍用 `block_pc` 产生索引，读出对应 set；
- 本拍用 `block_pc` 的 tag 做比较，命中则返回 BTB 项。

调用侧 `DecoupledBPUWithBTB` 每拍把全局的 `s0PC` 传给各组件做预测；`s0PC` 在上一拍会被“最终选择的预测结果（finalPred）”更新。

相关代码：
- `DecoupledBPUWithBTB::requestNewPrediction()` 用 `s0PC` 作为本拍各组件输入：`src/cpu/pred/btb/decoupled_bpred.cc:623-636`
- `DecoupledBPUWithBTB::makeNewPrediction()` 中 `s0PC` 更新为 `finalPred.getTarget(...)`：`src/cpu/pred/btb/decoupled_bpred.cc:699-720`
- ABTB 查找入口：`AheadBTB::putPCHistory()` -> `lookup(startAddr)`：`src/cpu/pred/btb/btb.cc:303-314`
- ABTB 前窥实现：上一拍 push set，本拍 pop set 比较；但 `current_tag` 取自“本拍传入的 `block_pc`”：`src/cpu/pred/btb/btb.cc:360, 371-390`

## 问题

- 来源于腾讯在做小测试时候发现的问题。
- 现在 ABTB 在做 tag 比对时，所用地址来源于“本拍传入的 `startAddr`（全局 `s0PC`）”，而这个 `s0PC` 已经包含上一拍“最终拼装后的预测结果”的影响。
- 这比硬件更“乐观”：真实 RTL 中，同级的 tag 比对应该使用该级“上一拍自己的预测结果”（例如 s1 级 UBtb/ABtb 的上一拍结果），而不是被后级（如 TAGE/ITTAGE/RAS 等）纠正后的全局结果。
- 后果：如果上一拍发生了重定向，即使 ABTB 的 tag 在本拍能匹配，也会被重定向刷掉，导致统计与 RTL 偏差，时序假设不严格。

## 设计目标

- 与 RTL 对齐：ABTB 的 tag 比对使用“当前级上一拍的预测地址”；index 仍使用上一拍的 PC 读 set（保持现有前窥队列语义）。
- 冷启动/未填满：保守处理为 miss（更贴近硬件）。
- s1 同级存在 UBTB 和 ABTB 两个预测源时，优先使用 UBTB 的预测地址作为下一拍 ABTB 的 tag 比对地址；若 UBTB 未命中，则使用 ABTB 自身的预测地址。
- 不改动外部接口与调用序，内部自洽。

## 方案概述

在 ABTB 内部增加一条“tag 比对地址队列”（与 ahead 阶数匹配，默认 1）：
- 读取 set 的行为不变（`aheadReadBtbEntries` 继续由传入 `startAddr` 推进）；
- 做 tag 比对时，不再用“本拍传入的 `startAddr` 计算 tag”，而是从“上一拍的 s1 预测结果”队列取出地址计算 `current_tag`；
- 在 `putPCHistory()` 末尾，当本拍 ABTB/UBTB 已生成预测后，计算“下一拍要用于 tag 比对的地址”并入队：
  - 若本拍 UBTB 命中：使用 UBTB 的 `getTarget(predictWidth)`（taken 目标或对齐后顺序块起始），作为下一拍 ABTB 的 tag 比对地址；
  - 否则：使用 ABTB 自己本拍的 `getTarget(predictWidth)`；
  - 维持队列长度不超过 `aheadPipelinedStages`。
- 在 `recoverHist()` 时清空该队列（以及原先的 `aheadReadBtbEntries`），确保重定向后不会错误沿用历史地址。
- 冷启动与队列未填满时，ABTB 返回 miss（更保守、贴近硬件）。

## 具体改动点

1) 数据结构
- 在 `AheadBTB` 增加 `std::queue<Addr> tagComparePCs;`，用于保存“下一拍用于 tag 比对的 PC”。

2) 查找路径
- `lookupSingleBlock(Addr block_pc)` 中：
  - 读取 set 入队逻辑保持不变；
  - 判断 `tagComparePCs.size() >= aheadPipelinedStages`：
    - 若满足：取队头 PC 计算 `current_tag = getTag(tag_pc)`，用于与“上一拍入队的 set”做比对；
    - 否则（冷启动/未填满）：本拍返回 miss；

3) 预测后回填“下一拍 tag 用 PC”
- 在 `putPCHistory()` 完成 `fillStagePredictions()` 之后：
  - 先判断 UBTB 是否命中（`stagePreds[0].btbEntries.size() > 0`）：
    - 若命中：`next_tag_pc = stagePreds[0].getTarget(predictWidth)`；
    - 否则：`next_tag_pc = stagePreds[<ABTB所处stage>].getTarget(predictWidth)`（当前 ABTB 为 `getDelay()==0`，可用 0 下标）；
  - `tagComparePCs.push(next_tag_pc)`，并裁剪至 `aheadPipelinedStages` 长度。

4) recover 路径
- `recoverHist()` 中，除了清空 `aheadReadBtbEntries`，也清空 `tagComparePCs`。

5) 统计与调试
- 增加适量 `DPRINTF(AheadPipeline, ...)`：
  - 打印用于 tag 比对的 PC 来源（UBTB/ABTB/冷启动 miss）；
  - 打印 `tagComparePCs` 队列深度与选择值。

## 时序与边界

- 与现有 ABTB 的“index 用上一拍，tag 用本拍”一致，但“本拍的 tag PC 来源”从全局 `s0PC` 修正为“该级上一拍的预测结果”。
- 冷启动：队列未填满时直接 miss；warmup 后行为稳定。
- 若下一步需要，也可以对 UBTB 做同类建模（让 UBTB 的 tag 也来源于其上一拍 s1 输出），但当前先不改动 UBTB，以便逐步验证策略。

## 兼容性与风险

- 外部接口与 Python 参数不变，纯属 ABTB 内部行为修正。
- `getDelay()==0` 的假设下，ABTB/UBTB 同为 s1 背靠背出结果；后续如改变 `aheadPipelinedStages`，方案也能随之工作（队列长度即为 ahead 阶数）。
- 若测试中发现“UBTB 优先级”需要调整（如在某些场景希望无条件优先 UBtb），可在“回填下一拍 tag PC”处微调选择策略。

## 验证建议

- 对比修正前后以下统计或 trace：
  - ABTB 命中/漏失、S0PredUseUBTB/S0PredUseABTB 计数（`AheadBTB::BTBStats`）；
  - AheadPipeline 的 DPRINTF：比对 tag 使用的 PC 来源、队列行为；
  - 系统级快速测试 `tests/main.py run --length quick --variant opt --isa RISCV`；
  - 与 RTL 的 fetch.trace/override 行为比对（如有对应日志）。

## 后续工作

- 可选：为 UBTB 增加同类“上一拍 s1 输出作为 tag 源”的开关，用于更严格模拟硬件；
- 基于结果决定是否将“UBTB 优先级”作为显式参数化行为；
- 完善单元测试（可复用 `test/abtb.test.cc` 的框架，添加“tag 源为 UBTB/ABTB/冷启动”的用例）。

