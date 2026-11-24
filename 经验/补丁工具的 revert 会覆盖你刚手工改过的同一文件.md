---
type: lesson
tags: [排查方法, 插件, 工具边界, dsh]
date: 2026-11-17
project: dsh（Deepseek harness）
source: 自身项目实践
summary: 补丁工具的 revert 会按 targetFiles 全量回写，可能覆盖你刚手工改过的同一文件
provenance: DEV_LOG〈2026-11-17 · dsh 核心升级 rc.3 与 purge 清除〉· commit 3179a2f · 2026-11-17 dsh 升级会话
status: verified
agents_md_feedback: 印证「安全原则 · 确认即保护 + 删除走 safe-rm」——这次不是删除而是"覆盖"，属同一类不可逆写操作；也印证「对抗性自检」——执行 revert 前应先问"它到底会写哪些文件"
---

# 补丁工具的 revert 会覆盖你刚手工改过的同一文件

## 症状

清理 `dsh-purge` 时按「先还原补丁、再删插件」的顺序执行 `--revert`。revert 报告 23 个文件全部「已还原」，看起来干净利落。但随后检查发现：

- 我刚加回 patch 的 `id: pty` 注入**又消失了**
- 之前修掉的 `tool-subagent-list-agents`（22 处）**全部复活**
- 文件行数回到 2862（旧 bak 的版本）

也就是说 revert 把 profile 的 `cordis.patch.yml` **整体回写成了 purge 上次打补丁时的快照**，覆盖了我在那之后做的所有手工编辑。

## 根因

purge 的 `revertAll()` 逻辑是：

```js
for (const fp of flattenTargetPaths(targetFiles(aiBase))) {
  const bak = fp + ".dshpurge.bak";
  if (fs.existsSync(bak)) {
    await fsp.copyFile(bak, fp);   // ← 无差别覆盖
    await fsp.unlink(bak);
  }
}
```

而 `targetFiles()` 的清单里**除了核心包，还包含 `profile-web`**：

```js
"profile-web": firstExisting([
  path.join(dshHome, "profiles", "web", "cordis.patch.yml"),
  ...
])
```

`cordis.patch.yml` 是**用户手工维护的配置文件**，不是 purge 生成的产物。但因为 purge 曾对它做过锚点替换并留了 bak，revert 就把它当成「自己改过的文件」一并回滚——**回滚粒度是整文件，不是 diff**。

## 代价

- 手工修复（pty 加回 + list-agents 移除）被打回原点，多花一轮：`git checkout HEAD -- <file>` 恢复 + 重新加 pty
- 若当时没有 git 记录该修复，这轮改动就真的丢了——**这次能救回全靠提交在前**

## 教训

**任何工具的 revert/restore 类操作，执行前先查清它的「目标文件清单」是否包含你不打算回滚的文件。** 补丁工具的目标清单常混入配置文件、宿主文件、甚至用户产物——它们的 bak 存在，只代表「曾被改过」，不代表「可以整体回滚」。

推广到一般情形：**快照式回滚（整文件覆盖）与期望式修复（精确改某几行）不能混用在同一文件上**。一旦某工具对某文件采用了快照回滚，就不要在该文件上做手工修改，除非接受被覆盖。

## 防复发

- [x] 恢复顺序：先 `git checkout HEAD -- <file>` 回到已知良好版本，再重做手工修改
- [x] 教训落盘：**先 revert 再改 patch，顺序不能反**（已写入 DEV_LOG 踩坑段）
- [ ] 更稳的做法：执行任何 revert 前，`grep` 其目标清单里的「非补丁产物」条目（配置文件/用户文件），确认是否需要先备份
- [ ] 结构上：手工维护的配置文件应有独立于补丁工具的版本控制兜底（本仓库靠 git，已满足）

## 关联

- [[直接改写宿主的补丁插件在 minor 升级会锚点漂移]]
- [[核心升级删除子路径导出会让整个 preset 系统静默禁用]]
