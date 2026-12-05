# Changelog

## 0.1.1 — 2026-12-05

- 文档：把 `resetLeaf()`（首条消息本身就是 leaf 时的硬撤销）标注为**契约外 best-effort**
  —— `ctx.sessionManager` 的类型是 `ReadonlySessionManager`，其中不含 `resetLeaf`；
  该分支用 `typeof` 守卫，宿主收紧时降级为提示「Hard undo unavailable here」，不影响其余撤销路径。
- 代码无变化。

## 0.1.0 — 2026-12-05

首个版本：`/undo`（alt+u）按栈序撤回当前分支最后一条 user 消息，可连按逐级回退；
`pi-undo-pin` 哨兵防 resume 复活、草稿守卫、执行中先 abort。不做 redo、不回滚文件副作用（用 `/tree` 找回）。
