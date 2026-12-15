---
type: lesson
tags: [排查方法, 插件, 升级, dsh]
date: 2026-12-13
project: dsh（Deepseek harness）
source: 自身项目实践
summary: 插件 engines.dsh 不匹配时整个 bundle 被静默跳过；升级后先跑 --dump-config 读 stderr
provenance: DEV_LOG〈2026-12-13 · dsh 核心升级 0.2.2-rc.3 → 0.3.0-rc.1 + 本地插件适配检查〉· 2026-12-13 dsh 升级会话
status: verified
agents_md_feedback: 印证「动手前自检 4 条：依赖与版本未明确→读依赖文件确认」——插件的 engines 字段与 peerDependencies 同等重要，且 engines 是运行时硬门禁；也印证「对抗性自检」——"启动成功、端口在听"不是插件可用的证据
---

# 插件 engines.dsh 是硬闸门，升级后先跑 dump-config 读 stderr

## 症状

dsh 核心从 `0.2.2-rc.3` 升到 `0.3.0-rc.1` 后，服务正常启动、端口正常监听、日志里没有任何 `error`。但：

- 某个插件（`dsh-ops`）在插件页"已安装插件"里**直接消失**，勾选框置灰；
- `--dump-config` 的 **stderr**（不是 stdout、不是 exit code）里有一行：

```
dsh: skipping profile bundle "dsh-ops": Error: Plugin dsh-ops@0.5.7 is incompatible
with dsh 0.3.0-rc.1: requirements {"engines.dsh":">=0.2.2-rc.1 <0.2.3-0 || 0.2.3-alpha.2"}.
Running it may cause crashes or data loss.
```

## 根因

两类静默失效同时存在：

1. **`engines.dsh` 是运行期硬门禁**，不是 npm 安装期的警告。范围不匹配 → 整个 bundle 层被跳过，插件不加载、不报错、exit code 仍是 0。上游没有兼容版本时（`latest` 就在墙外），只能移除出 `dsh.profile.bundles` 或授 `exact-version` 豁免。
2. **核心会直接删子包与服务方法**：`@deepseek-ai/dsh-tool-office` 在 0.3.0 消失（npm 止于 0.2.3-alpha.2），`ctx.tools.schemas()` 被改成 `getAll(scope)`。后者只在"调用时"炸，前端只显示一句「暂时无法读取 MCP 状态」，真正错误在网络层 response body：`{"ok":false,"error":{"message":"this.ctx.tools.schemas is not a function"}}`。

## 代价

- 第一轮判断「启动无错误 = 适配完成」，实际有 3 处功能已被静默摘除，靠 UI 逐页点才发现。
- 定位 `ctx.tools.schemas` 花了额外一轮：先查 console（无 error）、再看服务端日志（无 error），最后从 network 面板的 200 响应体里才拿到方法名。

## 教训

**升级后不要看"有没有报错"，要看"配置树能不能完整组装"**：`dsh --profile <name> --dump-config` 会把 bundle 跳过、patch entry 找不到、依赖缺失全部打到 stderr，一次跑完全暴露；`exit code 0` 不代表干净，必须读 stderr。

## 防复发

- [x] 升级流程第一步固定为 `--dump-config > /dev/null 2> /tmp/err` 并粘贴 stderr
- [x] 插件页逐页点一遍（每个插件一个设置页）而不是只看服务是否监听
- [x] 前端报"暂时无法读取/加载失败"时，先看 network 里该请求的 response body，而不是 console
- [ ] 升级检查清单里固化「engines.dsh 与 peerDependencies 一起核」？

## 关联

- [[核心升级删除子路径导出会让整个 preset 系统静默禁用]]
- [[直接改写宿主的补丁插件在 minor 升级会锚点漂移]]
- [[Zcode 记忆项目目录永远带 16 位哈希]]
