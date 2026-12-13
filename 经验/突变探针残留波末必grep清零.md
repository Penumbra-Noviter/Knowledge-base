---
type: lesson
tags: [测试, 质量门禁, 子代理]
date: 2026-09-20
project: Conver System
source: 自身项目实践
summary: 突变探针（MUTATION/PROBE/TEMP）会经子代理半成品残留进生产代码——波末/接手半成品第一件事 grep 清零扫描
provenance: DEV_LOG〈移动端角色对话打磨批次 chat-polish-aigs〉· 01 switchSwipe / 05 TEMP-EXPERIMENT 残留 · commit 9f68a9d · **2026-12-10 liikesim-rs 批次 26（TD-118 票 A）：子代理中断于还原步骤，`// MUTATION: resolve_connector_lengths(...)` 注释态落盘，全量测试 2 红暴露**
status: verified
agents_md_feedback: 印证「Falsify 快审」与测试诚实协议精神——突变验证的临时状态必须清场后复验，残留即测试环境泄漏进生产
---

# 突变探针残留：波末必 grep 清零

## 症状
批次内两票（01 switchSwipe、05 `TEMP-EXPERIMENT`）在生产代码中发现突变验证/实验探针残留——子代理完成「突变抽查后恢复」流程时漏恢复，半成品落盘带入生产。

## 变体（2026-12-10 liikesim-rs 批次 26 复证）：中断在「还原」这一步，残留以注释形态落盘

子代理（`impl-td118-a`）完成了全部实现与突变实验（注释掉后置 pass 调用 `// MUTATION: resolve_connector_lengths(...)` 验证测试变红），**随后在「还原 pass 并重建」这一步被中断**，完成通知照常送达。磁盘上留下的是**突变态**：`src/network.rs` 里那行是注释、主体实现完整、其余测试全绿。

**两个必须记住的点**：

1. **残留形态是「注释掉一行」，不是「多了一段探针代码」** ⇒ `grep -rn "MUTATION"` 照样命中，但若探针写成「把实现替换成一个看起来正常的等价写法」，关键字扫描会漏 ⇒ **关键字扫描只是第一道，第二道必须是「全量测试 + 抽查被注释/被替换处的行为」**。
2. **本批是「幸运失败模式」**：残留让 2 条测试变红（`parsed_connector_length_is_endpoint_geometry_not_attribute` 得 100 而非 50、退化守卫测试得 0 条诊断），主会话一跑 `cargo test` 就暴露。**危险的是行为不变的残留**（例如把口径 A 换成口径 B 而 B 在默认路网无差异）——那时测试全绿、grep 也未必命中。

⇒ 派单 prompt 应写明：**突变实验与还原是同一个不可分割步骤，要么「还原 + 全量测试绿」一起完成，要么不做突变**；主会话接手任何「做过突变实验」的子代理产出，第一动作固定为 `grep MUTATION` + 全量测试，两者都过才算数。

## 根因
突变验证（删分支/改写实现使测试变红）是开发期临时状态，依赖「事后恢复」的自觉；子代理批量落盘时恢复步骤可能被跳过（或恢复不完整），残留探针随 commit 进入生产代码。全量测试绿不保证探针清除——探针可能恰好不影响测试结果。

## 代价
波末审核 grep 扫描拦下（本批 0 泄漏进发布）；若未拦截，突变探针会改变生产行为（如 switchSwipe content 未覆写）——用户可见的隐性缺陷，且极难定位（测试全绿）。

## 教训
突变验证的临时状态是「必须清场后复验」的一等流程：探针残留的检测不能依赖实现者自觉，必须是门禁级扫描。

## 防复发
- 波末/接手子代理半成品第一件事：`grep -rn "MUTATION\|PROBE\|TEMP-EXPERIMENT" lib/ test/` 清零扫描。
- 子代理派发 prompt 显式要求「commit 前 grep 扫描残留并清除」作为硬性提交前置。
- [x] 已落实？

## 关联
- [[]]