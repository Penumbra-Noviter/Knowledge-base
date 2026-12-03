---
type: lesson
tags: [测试, oracle, 真值源, Trim, Unicode, 断言]
date: 2026-12-01
project: ctrl 脚本管理器
source: 自身项目实践
summary: 测试 oracle 用宿主语言近似实现被测语义时（Python strip() 冒充 .NET Trim()）会产生伪真值源，须显式枚举并加回归锚
provenance: DEV_LOG〈2026-12-01 td208-consume 批次〉修复轮 1 · commit db3c518 · 期末四轴 Falsify finding
status: verified
agents_md_feedback: 印证全局 AGENTS.md「对抗性自检——证伪输入不能只靠合成 fixture」与「契约锚」纪律：本条是 K2「oracle 必须是独立真值源」在**跨语言语义近似**上的具体失效形态
---

# 测试 oracle 的近似实现会变成伪真值源

## 症状

测试要为 PowerShell 谓词算「契约期望值」，于是在 Python 侧写：

```python
expected = PASS if value.strip().lower() in {"low", "medium"} else BLOCK
```

ploy 42 格全绿、全量测试全绿、变异实验全红——**看起来 oracle 是独立真值源**。

但期末 Falsify 轴构造 `'\x1clow'`：oracle 期望 PASS（Python `strip()` 剥掉 U+001C），谓词实得 BLOCK（.NET `Trim()` 不剥）。**oracle 与实现不一致，而错的是 oracle。**

## 根因

「用测试语言的库函数近似被测运行时的语义」是个**静默假设**：

- Python `str.strip()` 依 `str.isspace()`；.NET `String.Trim()` 依 `Char.IsWhiteSpace`。
- 两者实测：**Python 可剥 29 个码点，.NET 只剥 25 个**，分歧恰为 **U+001C–U+001F**（四个信息分隔符；Python 认作空白，.NET 不认）。方向单向，无反向分歧。
- 当前 42 格矩阵**零格触及** U+001C–1F → 现值全绿纯属侥幸，不是设计正确。

同批另一例：NFKC 归一的效果预估写「3 格翻 PASS」，实测 **4 格**（漏了 `fullwidth_medium`）——同属「我以为的语义」与实测不符。

## 代价

- 补 4 个探针 + 一条回归锚（修复轮 1）
- 若没被 Falsify 抓到：将来任何人补一个 `'\x1c...'` 格子，锚会**假红**（oracle 错而非实现错），排查方向从一开始就反了

## 教训

**oracle 里每出现一次「宿主语言的近似实现」，就要问一句「它与被测语义逐码点一致吗」，并显式枚举边界。**

可迁移判据三条：

1. **能枚举就枚举**：不写 `value.strip()`，写 `value.strip(_NET_TRIM_WS)` 并把 25 个码点逐项列出（列表本身就是文档）。
2. **docstring 必须写明差异**：不是「用 Trim 语义」，而是「**Python `str.strip()` 比 .NET `Trim()` 多剥 U+001C–U+001F**」——把踩坑点写成断言级事实。
3. **给差异点本身加锚**：新增探针覆盖分歧码点（本例 4 格 U+001C–1F 期望 BLOCK），谁把空白集放宽谁变红。

## 防复发

- [x] `_NET_TRIM_WS` 常量（显式 25 码点）+ `_t208_trim()`，`_t208_expected` 弃用 `str.strip()`
- [x] 新增 `test_ast_unit_t208_riskgate_trim_and_astral_boundaries`：4 格 U+001C–1F + 2 格星平面 + 4 组自检
- [x] 载重性实测：oracle 退回 `str.strip()` → 1 failed 命中 `trim/fs_1c`（不是「写了就算」）
- [x] ADR 已知边界记入「oracle 的 Trim ≠ Python `str.strip()`」一条

## 关联

- [[契约锚须按变体维度取样——字符串比较的collation陷阱]]（同批、同根因家族：都是「我以为的语义」与实测语义的缝隙）
- [[参考实现的实证结论必须在本机复验]]（同一精神：跨语言的语义等价不能凭「我知道它怎么工作」断言）
- [[证据文件的「跑过」须可追溯到那次输出]]（同批：结论必须从实测派生，不能从推断派生）
