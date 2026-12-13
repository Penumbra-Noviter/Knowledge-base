---
type: lesson
tags: [tooling, windows, powershell, worktree, variant-experiment]
date: 2026-12-06
project: liikesim-rs
source: 自身项目实践
summary: PowerShell 的 cd 不改 .NET 的 CurrentDirectory ⇒ [System.IO.File] 相对路径写到启动目录而非 worktree
provenance: DEV_LOG〈td-burnout 批次总结〉两个事故 · commit 100c441 · 2026-12-06 liikesim-rs td-burnout 会话
status: verified
agents_md_feedback: 印证全局 AGENTS.md「确认即保护」与「变异实验还原三件套」——补一条路径解析层面的具体坑
---

# `cd` 之后 .NET 相对路径仍写「启动目录」

## 症状

在 Windows 上用 PowerShell 做变异实验：

```powershell
cd D:\proj\.worktrees\T-02
$c = Get-Content tools\proto_smoke.py -Raw      # 读到了 worktree 的文件 ✓
[System.IO.File]::WriteAllText('tools\proto_smoke.py', $mut)
```

命令自报「mutation applied」，但**自己的 worktree `git status` 毫无变化**。几小时后在**主工作树**发现那行改动——已提交的源码被悄悄改了，而当时的操作者以为「替换没生效」。

## 根因

**PowerShell 的 `cd`（`Set-Location`）只改 `$PWD`，不改变 .NET 的 `Environment.CurrentDirectory`。**

- PS cmdlet（`Get-Content` / `Set-Content` / `Remove-Item`）用 `$PWD` 解析相对路径 ⇒ 落在 worktree
- .NET API（`[System.IO.File]::WriteAllText` / `[IO.File]::*` / `[IO.Directory]::*`）用 .NET CWD ⇒ 仍是**进程启动目录**

同一行命令里两个相对路径去了两个不同的地方，且**都不报错**。

## 代价

- 一次真实的残留：删掉了主树 `tools/proto_smoke.py` 的一行 `**no_window()`，未提交
- **更贵的后果**：并行的其它票跑冒烟时读到的是**被改过的主树文件** ⇒ 它们的证据一起失真，而它们无从知道自己被污染
- 靠另一票的 `doc_sync` 报「行数漂移」才偶然抓到；当事人自查了三次没想起来

## 教训

**`cd` 不是「切换相对路径基准」的同义词。** 任何通过语言运行时的文件 API（而非 shell 内建 cmdlet）做相对路径写，都要假设它用的是**进程启动目录**。

这条对「多工作树/多 sandbox 并行」的场景伤害最大：写到错的目录不报错，而错的目录恰好是别人正在用的目录。

## 防复发

- [x] **判据命令**（写文件前一行确认，成本 1 秒）：
      ```powershell
      "PS=$PWD"; "DOTNET=$([Environment]::CurrentDirectory)"
      ```
      两者不一致时**禁止**任何 `[System.IO.File]` 相对路径写
- [x] **改文件一律用编辑器工具**（`edit` / `write`），不用 shell 字符串拼接——本仓已因 PowerShell 拼接把 433 KB 源文件清成 0 字节
- [x] 必须用脚本生成时必须**绝对路径** + 写后 `git diff` 确认落点
- [x] **还原的机械判据**：`git diff --exit-code -- <file>`（exit 0 = 逐字节复原），别用肉眼看「看起来对了」
- [x] 已写进 `liikesim-rs/AGENTS.md` §6（含现象/根因/判据命令/防法四段）

## 关联

- [[变异实验的还原必须由机械判据确认]]（同一族的更一般形态：还原要有机械判据，不是一句话）
- [[并行worktree不要把target目录做成junction]]（同批次姊妹坑：并行隔离的另一种失效方式）
