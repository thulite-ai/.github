# Thulite Technologies

Zero-dependency, fail-closed Rust systems and AI-security tools, built in Canada.

[thulite.ca](https://thulite.ca) · [Hugging Face](https://huggingface.co/thulite) · [Security Policy](https://thulite.ca/security) · [`llms.txt`](https://thulite.ca/llms.txt)

## Open-Source Projects

| Project | Version | Focus | Summary |
|---|---|---|---|
| [**slipstone**](https://github.com/thulite-ai/slipstone) | `v0.5.0` | GPU inference | Zero-dependency Rust GPU inference engine for NVIDIA CUDA and Apple Metal 4 with hand-written PTX/MSL kernels and deterministic tracing. |
| [**redeye**](https://github.com/thulite-ai/redeye) | `v0.2.1` | AI firewall | Local zero-dependency firewall for MCP servers, coding-agent hooks (Claude Code, Codex, Cursor), and CLI pipes, with Apache-2.0 Q8 encoders on [Hugging Face](https://huggingface.co/thulite) and BLAKE3 hash-chained audits. |

## Engineering Standards

- **Zero external `crates.io` dependencies** across core libraries and CLIs (offline builds via `cargo test --offline`).
- **`#![forbid(unsafe_code)]`** wherever possible; any required OS or SIMD FFI is strictly isolated and tested.
- **Deterministic exit codes & verifiable artifacts:** SSH-signed Git tags, `SHA256SUMS` release manifests, and explicit non-claims.
- **Coordinated vulnerability disclosure:** see [SECURITY.md](../SECURITY.md) or [https://thulite.ca/security](https://thulite.ca/security).
