---
type: lesson
tags: [Python, pytest, coverage, src-layout, 覆盖率]
date: 2026-11-19
project: ctrl 脚本管理器
source: 自身项目实践
summary: src-layout（pytest.ini `pythonpath=src`）下 `--cov=<src 相对路径>`（如 --cov=src/ctrl/core/display_icc.py）报 module-not-imported / no data → 覆盖 0% 门禁假失败；须用模块名口径 `--cov=ctrl.core.display_icc` 才正确采集本文件
provenance: DEV_LOG〈2026-11-19 icc-mntr-filter 批次〉· T-195 evidence（命令 exit 1 / 模块名 exit 0 双记录）· 2026-11-19 ctrl kickoff 会话
status: verified
---

# src-layout 下 --cov 路径口径失效须用模块名口径

## 症状
T-195 本票范围测试按任务原文 `--cov=src/ctrl/core/display_icc.py --cov-fail-under=90` 运行，`exit 1`：报 `module-not-imported` / `no-data-collected`，覆盖报告「No data to report」→ 强制 fail-under=90 判「Total coverage: 0%」。**54 个测试本身全部通过**，纯覆盖采集假失败。换成 `--cov=ctrl.core.display_icc`（模块名）后 `exit 0`，本文件 168 stmts / 100%。

## 根因
本仓 pytest.ini 设 `pythonpath = src`（src-layout）。pytest-cov 的 `--cov=` 接受**路径或模块名**两种参数，但对路径形式按「从 sys.path 可导入的模块」匹配；src-layout 下 `src/` 不在 sys.path 根（pythonpath 把 `src` 加进去了，但相对路径 `src/ctrl/...` 不是可导入模块名），CountingImporter 收集不到 → no data。模块名形式 `ctrl.core.display_icc` 落在 `pythonpath=src` 提供的导入根上，正确采集。
另：目录口径 `--cov=src/ctrl/core` 会把兄弟模块计入（9.66% exit 1），不可用——它采集的是「目录内可导入模块合集」，与「本文件」意图不符。

## 代价
一次门禁误判（覆盖 0% 假红）+ 一轮口径排查；若实现者误以为测试挂了而重跑/重写，则是浪费时间。最坏情形：有人为了「让这个命令过」把覆盖率目标调低或给运行加 `--cov-fail-under=0`，埋下真实覆盖缺口。

## 教训
src-layout 项目里，**夹具级「本票文件范围覆盖率」命令一律用模块名口径**（`--cov=ctrl.core.<module>`），不用 `--cov=src/...` 路径；后者不是「等价写法」而是「另一个含义」。判断标准：`--cov=` 参数的语义 = "可导入的模块或模块选集"，不是 "文件路径"——路径在 pytest-cov 里是特例支持，遇到 src-layout 就退化成模块匹配。

## 防复发
- [x] 已落实：本项目 kickoff/Implement 任务原文统一写模块名口径 `--cov=ctrl.core.X --cov-fail-under=90`；全量 `--cov=src/ctrl`（目录形式）为仓库默认口径，仅期末主会话执行
- 见 persona「GUI 工单覆盖率口径怪癖」（2026-08-27）——GUI 场景（假 PySide6 sys.modules 懒加载）是同一根因的特例，本笔记为通用形态

## 关联
- [[覆盖率数字必须带口径声明]]
- [[GUI headless测试共享替身后必须弹出sys.modules缓存]]