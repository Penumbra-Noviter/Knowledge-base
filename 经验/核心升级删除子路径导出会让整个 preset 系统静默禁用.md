---
type: lesson
tags: [排查方法, 插件, 升级, dsh, cordis]
date: 2026-11-17
project: dsh（Deepseek harness）
source: 自身项目实践
summary: 包 exports 删掉子路径时，只在前端 console 留一句 never started，表现为全部会话不可用
provenance: DEV_LOG〈2026-11-17 · dsh 核心升级 0.2.2-rc.1 → 0.2.2-rc.3 与旧会话不可用修复〉· commit 8885875 · 基线 a1f7f5e · 2026-11-17 dsh 升级会话
status: verified
agents_md_feedback: 印证「对抗性自检（证伪取向）」——"UI 能打开"被当成"会话可用"的证伪对象是错的，真判据是能否发消息；也印证「动手前自检 4 条：API 签名/废弃状态→查官方文档不凭记忆」——包 exports 的子路径属于此类，必须核 package.json 的 exports 与 lib/ 实际文件
---

# 核心升级删除子路径导出，会让整个 preset 系统静默禁用

## 症状

dsh 核心从 `0.2.2-rc.1` 升到 `0.2.2-rc.3` 后，**所有会话**（新旧全部）打开后输入框显示「会话不可用」且为 disabled 态。页面本身正常加载、会话历史完整渲染、没有任何弹窗或错误页——所以第一反应是「旧会话数据坏了」。

真正的错误信号只在**浏览器 console 的 warning 级**，且只有一句：

```
new session failed: SessionCreateError: session create failed:
agent-preset/invalid: tool-subagent-list-agents
(@deepseek-ai/dsh-tool-subagent-control/list-agents): never started
```

## 根因

工作区的 `cordis.patch.yml` 在 10 个 agent preset 里都声明了一条：

```yaml
- id: tool-subagent-list-agents
  name: '@deepseek-ai/dsh-tool-subagent-control/list-agents'
```

这是**子路径导出**引用。逐版本核对目标包的 `package.json` → `exports`：

| 版本 | `exports` 是否含 `./list-agents` |
|---|---|
| 0.2.1-rc.5 / 0.2.2-rc.1 | ✅ 有（含 `./list-agents` + `./list-agents/locale/*`） |
| **0.2.2-rc.3** | ❌ **已移除**（只剩 `.`、`./src/*`、`./package.json`、`./locale/*.json`） |

rc.3 把该功能**合并进了主入口**——`lib/index.js` 自己 `registerListAgents()` 注册了 `list_agents` 工具（`lib/types/` 目录里只剩 `list-agents.js.map`，`.js` 本体已删）。

失败链条：

1. 子路径无法解析 → 该 entry「never started」
2. preset 装配校验要求所有声明条目都启动成功 → `agent-preset/invalid`
3. **所有**会话创建/续接都走 preset 校验 → 全部失败
4. 前端 `InputBar.tsx:90` 的 `live = input && keyboard && inputActions` 取不到会话 store → false
5. 输入框退化为 `placeholder.unavailable`（「会话不可用」）的不可编辑态

关键点：**这是一个「配置声明了不存在的模块」的错误，但错误被降级成 preset 校验失败，再由前端翻译成一句与根因毫无关联的 UI 文案**。从「会话不可用」四个字倒推不到「某个包的某个子路径没了」。

## 代价

- 现象层误判：先怀疑会话文件格式（v3/v4 混杂）、再怀疑 provider 路由（ok8888/DeepSeek key）、也查过服务端日志（全无报错），方向全部落空。真正突破靠的是**翻浏览器 console 的 warning 级日志**——而我一开始只看了 error 级（0 条）就跳过了。
- 会话文件层面白查：解压 `.jsonl.zstd`、对比 `session/end-seed` 标记、查投影缓存 `session_projcache/*.json`，全部健康，反过来加深了「数据坏了」的错觉。

## 教训

**核心跳版时，「子路径导出被删」是最隐蔽的破坏面——它不报错、不崩溃，只让声明它的配置项静默失效，再被上层翻译成完全无关的 UI 文案。** 核对手法不是看 id/name 能否解析，而是：

1. `grep` 目标包 `package.json` 的 `exports` 字段，确认每个被引用的子路径都还在
2. 对照 `lib/`（或 `dist/`）实际文件，确认子路径指向的 `.js` 本体没被删（本次 `lib/types/` 只剩 `.map` 无 `.js`，是典型痕迹）
3. **浏览器 console 的 warning 级必须查**，不能只看 error——防御式/校验式的失败常常只打 warning

## 防复发

- [x] 修复：移除 patch 里 11 处 `tool-subagent-list-agents` 条目块（功能已由主入口提供）
- [x] 验证：全量扫描 `list-agents` 引用归零；YAML 结构校验 22 条目；旧会话实测发消息成功回复
- [ ] 升级 checklist 增补：升级前对 `cordis.patch.yml` 里所有 `name: '@scope/pkg/subpath'` 形式的引用做一次 `exports` 存在性核对

## 关联

- [[直接改写宿主的补丁插件在 minor 升级会锚点漂移]]
- [[集成插件静默跳过等于从未生效]]
- [[配置修复的机制归因须以注入面声明为准]]
- [[插件 engines.dsh 是硬闸门，升级后先跑 dump-config 读 stderr]]

## 追加证据：2026-12-13（0.2.2-rc.3 → 0.3.0-rc.1）

核心不只删 `exports` 子路径，**也会删服务方法**，症状形态与本条同构（不报错、UI 文案无关）：

- `ctx.tools.schemas()` 在 0.3.0 被改为 `getAll(scope)` / `get(name, scope)` / `names(scope)`。调用方（第三方插件）在**加载时没事**，调用时才炸；前端只显示一句「暂时无法读取 MCP 状态」，服务端日志无 error、console 无 error。
- **真错误只在网络层 response body**：`POST /api/mcpPanel/status` 返回 HTTP 200，body 为 `{"ok":false,"error":{"code":"gateway/internal","message":"this.ctx.tools.schemas is not a function"}}`。
- 判据升级为三条：① 子路径 `exports`；② 被调用的服务方法是否还在（`grep` 服务类的 lib 实现）；③ **前端报"读取失败"先看 network 的 200 响应体**，不要停在 console 与日志。
