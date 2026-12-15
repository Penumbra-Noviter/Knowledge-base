---
type: lesson
tags: [testing, react, slots, contract]
date: 2026-12-14
project: DeepSeek Harness
source: 自身项目实践
summary: 桩替身把 React hook / slot API 签名抹平，自检全绿却在真实环境白屏；照抄同构参考实现比按名字臆测可靠。
provenance: DEV_LOG#2026-12-14·T-27 冒烟与修复 · commit 599ae3e · 会话 2026-12-14
status: verified
agents_md_feedback: 印证「真实验证」与「Falsify 快审」：合成 fixture 不能替代真实环境；解析器/适配器类证伪输入不能只靠合成 fixture。
---

# 桩替身掩盖真实 API 契约导致自检全绿但真实环境崩溃

## 症状
设置页「记忆」入口选中后右侧内容区全空白；console 报 `TypeError: selector is not a function` at `MemorySettingsSection`，`slot entry crashed in 'settings.section'`。

## 根因
`ctx.slots.inject.hooks` 里的 source 会被渲染层合成为 **selector hook**（`PropsHooks` → `use${Capitalize<N>}`，类型 `SnapshotSelectorHook<T>`），**必须传 selector**。原实现写成 `props.usePanels()` 不带参数 → `selector` 为 `undefined` → `memoizedSelector` 调用即抛。

此前的"仓库外一次性 harness"（`D:\tmp\memory-ui-merge-harness\run.mjs`）桩了 React 与 hook 形状，把 `usePanels` 定义为 `injected.hooks.panels.getSnapshot`（无 selector），因此断言全绿，但与真实渲染层契约不符。

## 代价
UI 上线后整块空白，用户无法打开记忆设置页；额外一轮 Playwright 定位 + 修复 + 重新冒烟。

## 教训
合成替身会抹平真实 API 的签名差异；照抄同构参考实现（如 `GeneralSection` 的 `useGroups((value) => value)`）比按名字臆测可靠。stub 的 hook 形状必须与真实渲染层一致，或直接在真实环境跑。

## 防复发
- [ ] client 插件新增 inject.hooks 时，对照至少一个已上线的同构插件（如 settings-general）的调用签名
- [ ] 桩替身测试明确标注"仅验逻辑，不验渲染契约"，不作为 UI 冒烟替代
- [x] 已落实：MemorySettingsSection 改为 `usePanels((value) => value)`

## 关联
- [[GUI headless测试共享替身后必须弹出sys.modules缓存.md]]
- [[合并后契约回归须跑全量或静态守卫.md]]
