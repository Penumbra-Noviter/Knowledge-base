---
type: lesson
tags: [build, cargo, worktree, concurrency, gate]
date: 2026-12-06
project: liikesim-rs
source: 自身项目实践
summary: 并行 worktree 共用同一个 target 目录会让 cargo 增量构建互串，读到别人的编译态
provenance: DEV_LOG〈td-burnout 批次总结〉事故二 · commit 100c441 · 2026-12-06 liikesim-rs td-burnout 会话
status: verified
agents_md_feedback: 印证全局 AGENTS.md「真实验证」——补一条「验证的输入可能不是你以为的那份源码」
---

# 并行 worktree 不要共用 `target`

## 症状

同一份代码，两个数字：

- 子智能体在自己的 worktree 里跑 `cargo build`，数出 `^warning:` = **18**
- 主会话同时在主树跑同一命令，数出 **16**

两边都「实测」了，都有输出，但结论矛盾。若直接采信任一方，就会把一次**假回归**当真回归去查。

## 根因

为跑轨迹/冒烟门禁，给各 worktree 建了 `target` **junction 指向主树的 `target/`**。

而主树 HEAD 在工作期间**已前进**（另一票合入，删了死代码）。于是：

- cargo 按 `target/` 里的指纹判断「哪些需要重编」
- 但源码在两棵树里**不是同一份**
- ⇒ 增量构建在两份源码之间来回 thrash，**worktree 里的 `cargo build` 可能重编的是主树的源码**

结果是「你以为在验证你的改动，其实在验证别人的」。

## 代价

- 一票据此写进证据的 `^warning:` 数字是错的（18 而非真值 16）
- 主会话必须**独立取证**才定案：`git show <自己的基线>:src/sim.rs` 证明源码未变 → 改隔离目录全量重编 → 主树 `cargo clean` + 全量重编 → 确认真值 16
- 该票此前还基于假数字推导过「我引入了 2 条警告」，属**被动误导**

## 教训

**`runs` junction 与 `target` junction 是两种东西**：

| junction | 性质 | 安全？ |
|---|---|---|
| `runs/` | 被测试/文档校验**只读**，不参与构建 | ✅ 安全，甚至推荐（避免每次 clone 几 GB 基准数据） |
| `target/` | **构建状态目录**（指纹、增量编译单元、产物） | ❌ 危险，多写者必然互串 |

判断标准不是「这个目录大不大、要不要共享」，而是**它有没有被并发写**。

## 防复发

- [x] **并行 worktree 各自独立 `target`**（让 cargo 自建，首次全量编译 ~30s，可接受），或**直接在主树跑构建类门禁**
- [x] 断言类门禁（`^warning:` 计数、测试数）必须注明**在哪个树、哪个 commit 上取的**
- [x] 遇到「同一份代码两个数」，第一步查 `git rev-parse HEAD` 与 `git status`，第二步查两者是否共用构建目录，**不要先去改代码**
- [x] 断 junction 用 `cmd /c rmdir <path>`（只删链接、目标完好），断完 `Test-Path` 复核
- [x] 已写进 `liikesim-rs/AGENTS.md` §6

## 关联

- [[cd之后dotnet相对路径仍写启动目录]]（同批次姊妹坑：并行隔离的另一条失效路径）
- [[测试直调内部函数替代被测路径等于没测]]（同一族：验证的输入不是你说的那个）
