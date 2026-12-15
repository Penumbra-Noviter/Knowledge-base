---
type: lesson
tags: [Rust, Windows, socket, 超时, 测试]
date: 2026-12-15
project: liikesim-rs
source: 自身项目实践
summary: Rust 在 Windows 上 try_clone 出的 TcpStream 不会同步后期 set_read_timeout 的更新——动态期限读循环须单句柄，且慢速分段测试要持续发包超过期限才能杀死按块重置变异
provenance: DEV_LOG.md〈批次 105 实现〉· commit 3fb11ef · 2026-12-15 liikesim-rs 会话
status: verified
---

# Windows：`try_clone` 后改 `set_read_timeout` 不传播给克隆读句柄

## 症状

`src/server.rs` 实现请求行总期限时，首版保留旧的 `let mut reader = BufReader::new(stream.try_clone()?);` 读写分离：
- 初始 `stream.set_read_timeout(Some(read_timeout))` 在 `try_clone()` 之前设置，克隆读者继承初始 5s；
- 进入行期限后每轮在**原句柄**调用 `stream.set_read_timeout(Some(effective_timeout))`（250ms）；
- 实测读循环仍等到初始 5s 才超时：测试「空闲半行应在 250ms 行期限断连」在 3s 客户端读超时处失败，服务端没有行期限日志；客户端断开后才报 `read error: os error 10053`。

同一份代码在 Linux 语义下可能表现不同（共享 socket 选项），使问题在 Windows 本地测试暴露。

## 根因

Windows 上 `TcpStream::try_clone` 产生的句柄，对原句柄后期调用的 `set_read_timeout` 没有传播给已克隆的读句柄（socket 超时更新不共享到该副本）。动态计算剩余期限的读循环依赖每次读前更新超时，读写分离的 clone 形态破坏了这一前提。

## 教训

- **期限是动态的 → 读写共用同一个 `BufReader<TcpStream>`**（`reader.get_ref().set_read_timeout(...)`、`reader.get_mut().write_all(...)`），省掉 clone 与传播假设。
- **慢速分段测试要持续发送超过总期限**：首版仅发 9 字节就停，变异「每块重置 deadline」在最后一块后仍会被 500ms 无字节超时杀死（测试假存活）；改为持续 15 段约 1.2s 发包并在末尾用 300ms 读窗口断言，变异 2 才变红。

## 防复发

- [x] `handle_client_with_limits` 用单一 `BufReader<TcpStream>`，无 `try_clone`
- [x] 测试 `slow_segmented_request_exceeding_line_deadline_disconnects_and_service_recovers` 持续发包跨期限 + 紧接新客户端恢复
- [x] 两条定点突变（忽略期限 / 每块重置期限）均实测变红后还原复跑绿
- [x] 证据：`.scratch/t105-input-server-hardening/evidence/T-105B.md`
