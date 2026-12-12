---
paths:
  - "src/**/*"
  - "tests/**/*"
  - "scripts/**/*"
  - "distribution/**/*"
  - "Cargo.toml"
---

# 验收边界

- 限制构建并行度，测试隔离 HOME、TERM、COLORTERM 和 NO_COLOR。仅主 Agent 操作构建，使用本次生成的二进制。失败时用 `cargo test --locked --no-fail-fast` 收集完整结果。
- 终端改动在 48×16、缩放、浅深色和真实终端下核对焦点、信号、断开与退出恢复。首页静置时不要持续扫描。交互与采集分别参考 `tests/tui_signals.rs`、`tests/collection_live.rs` 与 `tests/cpu_load.rs`，长时间实验先确认副作用。
- 保持短标识与完整样本绑定，失效的完整标识不能改绑。区分首次 CPU 采样与真实零值。验证异常、归属冲突与脱敏，不能仅凭进程名称归类。
- 安装器校验后再原子替换，失败保留旧程序。不得自动提权、改写用户 shell 设置、移除隔离属性或绕过系统校验。单独核对 `distribution/latest-version.txt` 与第三方声明，保留许可。未在相应平台或干净账号验证的内容注明限制。
