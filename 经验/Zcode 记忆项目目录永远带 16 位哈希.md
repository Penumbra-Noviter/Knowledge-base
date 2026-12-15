---
type: lesson
tags: [数据一致性, zcode, 记忆, 插件, slug]
date: 2026-12-13
project: dsh（Deepseek harness）
source: 自身项目实践
summary: Zcode 项目记忆目录永远带 16 位哈希，出现无哈希目录必是第三方写入，须查写入方的 slug 校验
provenance: DEV_LOG〈2026-12-13（续）· 卸载 dsh-ops / dsh-notify + Zcode 记忆区分裂治理〉· 官方源码 zai-org/ZCode apps/zcode-cli/packages/core/src/memory/project-root.ts · 2026-12-13 dsh 会话
status: verified
agents_md_feedback: 印证「解析器/适配器类的证伪输入不能只靠合成 fixture——须补真实样本」——只看代码会以为"裸 label 也能用"，真实目录分布（5 个无哈希目录、最晚当天仍在写）才暴露写入方缺陷；也印证「单一事实来源」——同一记忆被写成两份后，读侧把旧副本当"其它项目"注入
---

# Zcode 记忆项目目录永远带 16 位哈希

## 症状

`~/.zcode/cli/memories/projects/` 里，同一个项目出现两个记忆区：

```
hanhua/                     7 条   ← 无哈希
hanhua-1521e621d1e39a58/  219 条   ← 带哈希
```

同名记忆两版并存，较新的更正写在无哈希目录里，Zcode 界面与项目级上下文注入只认带哈希目录。12 个"孤本"（只存在于无哈希目录）从来没有被 Zcode 看到过。

## 根因

官方实现（`apps/zcode-cli/packages/core/src/memory/project-root.ts`）**永远**拼哈希：

```ts
const keySource = workspaceIdentity || (win32 ? path.toLowerCase() : path);
const slug = workspaceIdentity ? "project" : sanitizeProjectSlug(basename(path));
join(root, "memories", "projects", `${slug}-${hash}`, "memory")
```

所以合法目录只有 `「<目录名>-<hash>」` 与 `「project-<hash>」` 两种，**不存在无哈希形态**。无哈希目录是第三方写入方造成的——本例是共享记忆插件的 `resolveToolProject()` 把显式传入的裸 label 直接当目录名（只拒路径分隔符），于是 `memory_write(project:"liikesim-rs")` 凭空开出第二个区。

## 代价

- 5 个项目 / 18 条记忆分裂，其中 12 条对 Zcode 完全不可见；
- 6 条同名重复，读侧把旧副本当"其它项目"注入上下文，同一事实两个版本同时进模型；
- 治理需要逐条比对内容（不能按"旧的就丢"——无哈希版反而可能是 dsh 写的更新更正），并重建索引。

## 教训

**任何"与外部系统同区读写"的适配层，都必须把外部系统的目录命名规则当契约校验，而不是当自由字符串接收**：结构不合法的输入应当解析到合法实体或直接报错，绝不静默新建。

## 防复发

- [x] 写入前 slug 校验：已存在目录 → 原样；裸 label / 陈旧哈希 → 按 label 唯一匹配归位；结构合法的新 slug → 允许新建；多义或无匹配 → 报错并列候选
- [x] 自检覆盖 7 条断言（含"解析过程未创建裸 label 目录"），并做变异检验确认断言真会变红
- [x] 历史数据归并前全量备份到仓库 `.scratch/`，按「较新 mtime 胜」处理冲突
- [ ] 定期巡检：`ls projects/ | grep -vE -- '-[0-9a-f]{16}$'` 应为空

## 关联

- [[插件 engines.dsh 是硬闸门，升级后先跑 dump-config 读 stderr]]
- [[核心升级删除子路径导出会让整个 preset 系统静默禁用]]
