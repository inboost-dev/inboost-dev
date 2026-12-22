# InBoost Technologies

InBoost builds local developer tools, inference runtimes, and benchmark suites for AI coding agents such as Claude Code, Codex CLI, Cursor, and OpenHands. The tools run on the local CPU to handle structural code search, AST outlines, test-log compression, syntax verification, and tool-call parsing.

[Website](https://inboost.pro) | [GitHub Issue Demo](https://agent-demo.inboost.pro) | [inboost-longrun](https://github.com/inboost-dev/inboost-longrun)

## Projects

* [`inboost-longrun`](https://github.com/inboost-dev/inboost-longrun): Community Edition offline Go binary (`CGO_ENABLED=0`) with 9 passive L0 MCP tools and a matching CLI. It compresses failing test logs, builds Go and Python AST outlines with line ranges, and checks syntax and diff scope locally with no hooks and no telemetry (BSL 1.1, converts to MIT on `2029-12-06`). Built for fast open and mass-market models at the DeepSeek Flash tier, where local log compression and bounded AST reads cut context waste and improve patch accuracy.
* [`agent-tool-parser`](https://github.com/inboost-dev/agent-tool-parser): Dual-engine Rust and Python parser for LLM tool calls with streaming JSON repair and zero Python dependencies. Published on PyPI as `agent-tool-parser` and on Crates.io as `agent-tool-parser-core`.
* [`inboost-ai-longrun-runtime`](https://github.com/inboost-dev/inboost-ai-longrun-runtime): Prebuilt binary, npm, and PyPI distribution channel for `inboost-longrun`.
* [`inboost-ai-proxy-runtime`](https://github.com/inboost-dev/inboost-ai-proxy-runtime): Local inference proxy with prompt cache alignment and fallback routing across local and hosted models.
* [`homebrew-tap`](https://github.com/inboost-dev/homebrew-tap): Homebrew tap for installing `inboost-longrun` on macOS and Linux.

## Measured results

With [`inboost-longrun`](https://github.com/inboost-dev/inboost-longrun) Community Edition (passive L0 MCP), on 15 post-cutoff `DeepSWE` tasks with web access disabled, `DeepSeek-V4.1-Flash` improved from 6/15 (40.0%) to 10/15 (66.7%, +26.7 pp) across 69 tool calls, and the average partial test pass score rose from 0.842 to 0.927.

Full `DeepSWE Clean90` results apply strictly to InBoost LongRun Pro (commercial harness-aware CLI integration for frontier coding agents). Across all 90 post-cutoff tasks in Docker (180 paired runs on `Claude Sonnet 5.5` and `Codex gpt-6.2-sol`, `web=0`, stripped git history), InBoost LongRun Pro raised overall resolve rate from 121/180 (67.2%) to 127/180 (70.6%, +3.3 pp), cut non-cached input tokens by 13.3% (8.80M to 7.63M), and reduced total wall-clock time by 6.3%. On `Claude Sonnet 5.5` alone, resolve rate rose from 55.6% to 63.3% (+7.8 pp) with 15.9% fewer non-cached input tokens. On official `SWE-bench Verified` (10 tasks in Docker, `MiniMax-M3`), the full InBoost runtime raised resolved tasks from 2/10 (20.0%) to 5/10 (50.0%), cut API spend by 44.3% ($0.167 to $0.093), and cut wall-clock time by 54.7%.

You can check the local CPU compression directly without an API key by running `./examples/demo/run_demo.sh` inside [`inboost-longrun`](https://github.com/inboost-dev/inboost-longrun). In about one second, it compresses a 194-line failing `unittest` log (~18.3 KB) to 27 lines (~1.6 KB, -91.4% bytes) while keeping the failing test, user frame, and `ZeroDivisionError`, and shrinks a 127-line Python module (4.8 KB) to a 31-line AST outline (2.0 KB). Reproduction steps live in [`docs/BENCHMARKS.md`](https://github.com/inboost-dev/inboost-longrun/blob/main/docs/BENCHMARKS.md).

## Quick start

Install `inboost-longrun` Community Edition (for DeepSeek Flash and similar open or mass-market models):

```bash
npm install -g inboost-longrun
# or
pip install inboost-longrun
# or
brew install inboost-dev/tap/inboost-longrun
```

Register the MCP server in your CLI client:

```bash
claude mcp add --transport stdio --scope user inboost-longrun -- inboost-longrun
# or
codex mcp add inboost-longrun -- inboost-longrun
```

For Python environments that only need tool-call parsing:

```bash
pip install agent-tool-parser
```
