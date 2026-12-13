---
type: lesson
tags: [协议复刻, 公共helper, null语义, 跨族差异, 假绿测试]
date: 2026-12-05
project: liikesim-rs
source: 自身项目实践
summary: 同一个字段在不同族的 null/缺失语义可能相反，抽成公共 helper 会串错族——而且错值会被一条「注释写错了理由」的绿测试锁死
provenance: DEV_LOG〈M6 批次总结〉· 波末增量审核 F-01（Critical）→ 修复轮 · 源码 ClientRequest.java:1853-1862 vs PedestrianValueRetrieval.java:39-41
status: verified
agents_md_feedback: 印证「复用既有 helper 必须核对源码函数名 + 行号」，本条补上「同一 helper 名在两族语义相反」这一面
---

# 同字段跨族抽公共 helper：null 语义可能正好相反

## 症状

M6 一次交付里有两个族都要处理 `attributes` 参数：

- **非机动车族**：`ClientRequest.listValue(Object value)` 第一行是
  `if (value == null) throw new IllegalArgumentException("缺少attributes参数");`
  ⇒ **缺键** 与 **显式 `null`** 都回「缺少参数」；
- **行人族**：`PedestrianValueRetrieval.getSinglePeopleInfo` 直接 `if (!(attributes instanceof List)) throw "...attributes不是列表类型"`
  ⇒ 缺键与显式 `null` 都落到**形态错**。

两个族连错误串都不同（`缺少attributes参数` / `attributes不是列表类型` / `attributes必须是列表`）。

实现时把「取列表参数」抽成了一个公共 helper，其中 `match` 分支漏了 `!is_null()` 过滤
（同模块另三个 helper 都写了），于是：

- `attributes: null` ⇒ 走了「非列表」分支，回 `attributes必须是列表`（错）；
- 正确的族内路径应回 `缺少attributes参数`。

## 为什么没被测试抓住

当时那条断言**把错值写成了期望**，还附了一句注释解释「为什么这样算对」：

```rust
assert_eq!(list_value(Some(&json!(null))), Err("attributes必须是列表"),
           "null 不是列表（外层已判存在）");
```

注释里的「外层已判存在」是**假的**——`list_value` 自己就是外层（对应 `ClientRequest.listValue`），
它上面没有任何第二层。⇒ 一条**理由写错的注释**把错值加固成了「有据可依的契约」。

## 判据

1. **抽 helper 前，把每个族的 `null` / 缺键 / 空数组三种形态各跑一遍原版**，不要只看「字段同名、含义相近」。
   同名不同义时，**宁可不共享**（两族各写一套，甚至串都不共用）。
2. **注释里的因果要能被验证**：「外层已判 X」这类断言，去数一遍调用栈——外层真的判了吗？
   判不了就把注释写成「待核实」而不是写成结论。
3. **评审 Falsify 用「删路径唯一行」**：把 `value.filter(|v| !v.is_null())` 里的 `!v.is_null()` 删掉
   （不是删整个函数），看断言是否变红。删整个函数会被别的测试连带杀死，掩盖伪测试。
4. 「两族串不同」本身是一条**可断言的不变量**：加一条「同一输入在两族回不同串」的对照测试，
   任何「顺手合并 helper」的重构都会当场撞红。
