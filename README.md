# Euisuh Jeong

AI/ML research engineer in the Republic of Korea Air Force (2025 to 2026), research engineer at QCRI on aiXamine (2023 to 2025), software engineer at KARTY (2022 to 2023). B.S. CS, Carnegie Mellon; M.S. Data Science and Engineering, HBKU. Papers in KOSAP; extended abstract at KSMI 2026.

[Website](https://uiseoya.com) · [LinkedIn](https://linkedin.com/in/euisuh) · [Hugging Face](https://huggingface.co/euisuh) · euisuh.jeong@gmail.com

My public repositories are mostly small, runnable studies of security problems around LLMs and ML tooling, plus some music-tagging research code. Where a repo reports numbers, its README says what the corpus is and where the limits are.

## Selected repositories

- [research-gumiho](https://github.com/euisuh/research-gumiho): benchmark for indirect prompt injection against tool-using LLM agents (24 scenarios, 5 injection channels, 6 defenses, paired benign utility).
- [research-modelscan-eval](https://github.com/euisuh/research-modelscan-eval): meta-benchmark of static ML supply-chain scanners (picklescan, modelscan) on a labeled synthetic malicious-model corpus. Small corpus; the README states the caveats.
- [CVEFixesUtil](https://github.com/euisuh/CVEFixesUtil): turns the CVEfixes database into paired vulnerable/fixed functions and scores open-weight code LLMs on detecting the vulnerability.
- [cheoyong](https://github.com/euisuh/cheoyong): policy layer for LLM agent tool calls (allow, deny, rate-limit, escalate, audit), fail-closed, with a Claude Code PreToolUse hook.
- [audio-command-span-gating-demo](https://github.com/euisuh/audio-command-span-gating-demo): small CPU demo of word-level versus utterance-level watermark gating for voice-agent commands, on synthetic speech. It reproduces prior-art ideas and claims no novelty.
- [atgnn-genre](https://github.com/euisuh/atgnn-genre): hierarchical music-tagging graph neural network on MTG-Jamendo. Research code in progress; no results committed yet.
- [hanja-trainer](https://github.com/euisuh/hanja-trainer): spaced-repetition trainer that teaches each character across Korean Hanja, Japanese Kanji and Chinese Hanzi, with a conversation practice mode. Live at [hanja.uiseoya.com](https://hanja.uiseoya.com); iOS and Android wrappers build in CI but are not in any store.

## Also

- [research-circle-tube-vacancy](https://github.com/euisuh/research-circle-tube-vacancy): proofs, code and manuscript on shrinking tubes around a circular billiard orbit. Not peer reviewed.
- [nginx-proxy-manager-mcp](https://github.com/euisuh/nginx-proxy-manager-mcp) and [caddy-mcp](https://github.com/euisuh/caddy-mcp): MCP servers for homelab reverse proxies, with dry-run previews and read-only modes.

## Open-source contributions

Merged pull requests:

- [huggingface/peft #4172](https://github.com/huggingface/peft/pull/4172): warns when LoRA training touches special tokens whose input embedding is all zero (from my issue [#4130](https://github.com/huggingface/peft/issues/4130)).
- [vllm-project/vllm #49654](https://github.com/vllm-project/vllm/pull/49654): fixes broken anchor links in the serving, pooling and MoE docs.
- [sorenisanerd/gotty #112](https://github.com/sorenisanerd/gotty/pull/112): applies terminal preferences before xterm opens.
- [punkpeye/awesome-mcp-servers #16295](https://github.com/punkpeye/awesome-mcp-servers/pull/16295): lists nginx-proxy-manager-mcp.
- storytold Craft apps: fixes to MCP reply handling, request queues and saved state in figcraft ([#211](https://github.com/storytold/figcraft/pull/211), [#212](https://github.com/storytold/figcraft/pull/212), [#213](https://github.com/storytold/figcraft/pull/213), [#214](https://github.com/storytold/figcraft/pull/214)), lightcraft ([#1688](https://github.com/storytold/lightcraft/pull/1688)), vectorcraft ([#1761](https://github.com/storytold/vectorcraft/pull/1761)), soundcraft ([#497](https://github.com/storytold/soundcraft/pull/497), [#662](https://github.com/storytold/soundcraft/pull/662)), gridcraft ([#1470](https://github.com/storytold/gridcraft/pull/1470)), photocraft ([#6896](https://github.com/storytold/photocraft/pull/6896)) and craft-libs ([#107](https://github.com/storytold/craft-libs/pull/107)).

Issues fixed or taken up by maintainers:

- [huggingface/transformers #49293](https://github.com/huggingface/transformers/issues/49293): WatermarkDetector scores depended on batch order when rows had mixed BOS prefixes; fixed in [#49496](https://github.com/huggingface/transformers/pull/49496).
- [UKGovernmentBEIS/control-arena #938](https://github.com/UKGovernmentBEIS/control-arena/issues/938): `compute_safety` did not spend the stated audit budget (ties under-spend, interpolation can over-spend); two fix PRs are open.
- [liketrek/TREK #554](https://github.com/liketrek/TREK/issues/554): Google Maps links used raw coordinates instead of the place name; fixed upstream.
- storytold/deckcraft [#718](https://github.com/storytold/deckcraft/issues/718), [#719](https://github.com/storytold/deckcraft/issues/719) and [#868](https://github.com/storytold/deckcraft/issues/868), and storytold/lightcraft [#1716](https://github.com/storytold/lightcraft/issues/1716): MCP reply validation, timed-out control requests and PPTX chart labels; all fixed.
