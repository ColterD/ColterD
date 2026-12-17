# Colter Dahlberg

**AI platforms & inference · Windows infrastructure engineering**

What happens when an AI agent says it ran a tool but never made the call? In my independent AI projects, I benchmark LLM inference on a single GPU and build tests that catch missed tool calls.

[Portfolio](https://colter.dev/) · [LinkedIn](https://www.linkedin.com/in/colter-dahlberg/)

## Independent AI labs

- **[LLM Inference Benchmark Lab](https://github.com/ColterD/llm-inference-benchmark-lab)** — On my RTX 4090, speculative decoding raised the median completion rate from 93.5 to 135.4 tokens/s on six prompts run twice. Replay the measurements and see why two capped responses warrant a closer look.
- **[Agent Reliability Lab](https://github.com/ColterD/agent-reliability-lab)** — A Python exercise with synthetic traces. One variant stopped promising tool calls it never made, but both verified just one of eight tasks. The audit separates a successful tool response from a confirmed outcome.

## Open-source contributions

- **OpenViking** — I [investigated retrieval timeouts](https://github.com/volcengine/OpenViking/issues/3493) and added a way to [pass provider-specific options to the OpenAI embedder](https://github.com/volcengine/OpenViking/pull/3495). I also [fixed how dashboards identify MCP traffic](https://github.com/volcengine/OpenViking/pull/3494).
- **NornicDB** — I [fixed the configuration path](https://github.com/orneryd/NornicDB/pull/1) so the embedding client receives the API key supplied to the server.
- **Frayd** — I added a [reproducible Docker setup](https://github.com/kattiest/Frayd/pull/1) and helped [preserve media state](https://github.com/kattiest/Frayd/pull/5).
- **gtk-rs** — I contributed fixes to [Rust bindings for GLib](https://github.com/gtk-rs/gtk-rs-core/pull/2130) and [dependency checks for GTK 4](https://github.com/gtk-rs/gtk4-rs/pull/2420).

[More merged changes and issue reports](https://github.com/ColterD/ColterD/blob/main/CONTRIBUTIONS.md) · OpenViking MCP observability, Hermes Agent, Paperclip and Google Drive MCP

## My projects

- **[Screenarr](https://github.com/ColterD/screenarr)** — An experimental API bridge that lets OnScreen send media requests to MediaManager without modifying OnScreen.
- **[colter.dev](https://github.com/ColterD/colter.dev)** — My portfolio runs on a Cloudflare Worker with automated tests and a live project tracker.

## Infrastructure background

My professional background is in Windows Server, PowerShell, Active Directory, VMware and Hyper-V. I bring that operations experience to AI work by testing failure cases and measuring output quality separately from speed. I use AI-assisted coding daily.
