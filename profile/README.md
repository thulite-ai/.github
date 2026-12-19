# Thulite Technologies

Zero-dependency, fail-closed Rust systems and AI-security tools, built in Canada.

[thulite.ca](https://thulite.ca) · [Hugging Face](https://huggingface.co/thulite) · [Agent Skills](https://github.com/thulite-ai/skills) · [Security Policy](https://thulite.ca/security) · [`llms.txt`](https://thulite.ca/llms.txt)

## Open-Source Projects

| Project | Version | Focus | Summary |
|---|---|---|---|
| [**slipstone**](https://github.com/thulite-ai/slipstone) | `v0.11.0` | GPU inference | Zero-dependency Rust GPU inference engine for NVIDIA CUDA and Apple Metal 4 with hand-written PTX/MSL kernels and deterministic tracing. |
| [**redeye**](https://github.com/thulite-ai/redeye) | `v0.3.0` | AI firewall | Local zero-dependency firewall for MCP servers, coding-agent hooks (Claude Code, Codex, Grok Build), and CLI pipes, with Apache-2.0 Q8 encoders on [Hugging Face](https://huggingface.co/thulite) and BLAKE3 hash-chained audits. |
| [**scopedrift**](https://github.com/thulite-ai/scopedrift) | `v0.2.0` | MCP & A2A verification | Deterministic MCP 2026-07-28 and A2A Agent Card diff engine, isolated widening witnesses, monotonic attenuation checker, live stdio/HTTP probe, OpenSSH lockfiles, and [browser WASM lab](https://thulite-ai.github.io/scopedrift/). |
| [**toolmark**](https://github.com/thulite-ai/toolmark) | `v0.3.1` | Crypto verification | Pre-LTO assembly and post-LTO binary constant-time auditor across x86-64, AArch64, and RV64 for divisions, branches, secret-indexed loads, transitive call & symbol closure, hardware timing profiles, and byte-level wipe maps. |
| [**subreap**](https://github.com/thulite-ai/subreap) | `v0.2.0` | Process confinement | Linux `PR_SET_CHILD_SUBREAPER` + delegated cgroup v2 harness catching leaked descendants after stdio closes, with held-resource forensics and pipe/`flock`/FIFO deadlock autopsy SVG graphs. |
| [**skiptrace**](https://github.com/thulite-ai/skiptrace) | `v0.2.0` | CI auditing | `strace`-backed auditor for GitHub Actions and `dorny/paths-filter` rules, catching missed triggers, `ENOENT` ghost build inputs, and repo blind spots with offline HTML coverage matrices. |

## Install Agent Skills (One Command)

Teach Claude Code, Codex, Grok Build, or Antigravity how to invoke Thulite's tools accurately:

```sh
agy plugin install https://github.com/thulite-ai/skills       # Antigravity
/plugin marketplace add thulite-ai/skills                     # Claude Code
codex plugin marketplace add https://github.com/thulite-ai/skills  # Codex
/add-plugin thulite-ai/skills                                 # Grok Build
npx skills add thulite-ai/skills                              # Portable CLI
```

## Engineering Standards

- **Zero external `crates.io` dependencies** across core libraries and CLIs (offline builds via `cargo test --offline`).
- **`#![forbid(unsafe_code)]`** wherever possible; any required OS or SIMD FFI is strictly isolated and tested.
- **Canonical offline receipts:** [`thulite-evidence-v1`](https://thulite.ca/schemas/thulite-evidence-v1.json) 11-key envelopes with explicit `non_claims`, tool-specific exit codes (use `subreap --exit-mode thulite` for `0`/`1`/`2`), SSH-signed Git tags, and `SHA256SUMS` archives.
- **Coordinated vulnerability disclosure:** see [SECURITY.md](../SECURITY.md) or [https://thulite.ca/security](https://thulite.ca/security).
