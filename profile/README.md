# AI Ecoverse

**The world's trailing AI Lab - Made with ❤️ in `Berlin`**

Tools for coding agents and the people who work with them.

> 🍦 **Brain Freezes**: get-togethers for the [SLICC](https://www.sliccy.com) crowd. [Upcoming & past events →](https://github.com/ai-ecoverse/.github/blob/main/brain-freezes/README.md)

## 🍦 SLICC 7

SLICC, the Self-Licking Ice Cream Cone, is an AI agent that lives in your browser. SLICC 7 is built around a WebAssembly kernel that runs real GNU tools, bash included, in the browser against its own file system. Website: [www.sliccy.com](https://www.sliccy.com).

| Where | How |
|---|---|
| In the browser | [www.sliccy.ai/7/](https://www.sliccy.ai/7/) |
| On a Mac | [Sliccy](https://www.sliccy.ai/download/sliccy.dmg), the Mac app. Apple silicon, macOS 26 or later; on other Macs, use the browser |
| From a terminal | `npx sliccy`, or `curl -fsSL https://get.sliccy.ai/slicc \| sh` (Windows: `irm https://get.sliccy.ai/slicc.ps1 \| iex`) |
| In Chrome | the [SLICC extension](https://chromewebstore.google.com/detail/slicc/akjjllgokmbgpbdbmafpiefnhidlmbgf), which opens SLICC 7 |

**Core**

- [slicc-bios](https://github.com/ai-ecoverse/slicc-bios): boots SLICC 7 into the browser's storage and serves its UI from there
- [slicc-agent](https://github.com/ai-ecoverse/slicc-agent): the agent (cones, scoops, tools, memory), on pi's durable harness
- [slicc-kernel](https://github.com/ai-ecoverse/slicc-kernel): the WebAssembly process kernel that runs GNU bash and other programs in the browser, with fork, pipes and signals
- [slicc-spectrum](https://github.com/ai-ecoverse/slicc-spectrum): SLICC's UI as web components, including its terminal
- [slicc-webcomponents](https://github.com/ai-ecoverse/slicc-webcomponents): the future home of SLICC's shared Spectrum Web Components (empty for now)
- [slicc-vault](https://github.com/ai-ecoverse/slicc-vault): the separate-origin vault for sealed secrets, OAuth tokens and model and MCP credentials
- [slicc-scrub](https://github.com/ai-ecoverse/slicc-scrub): the secret scrubber the vault, the kernel and the agent share

**Apps and clients**

- [sliccy-app](https://github.com/ai-ecoverse/sliccy-app): Sliccy, the Mac app
- [slicc-cli](https://github.com/ai-ecoverse/slicc-cli): `slicc` and `npx sliccy`, which share a machine's network, compute and browsers with SLICC 7 over WebRTC
- [slicc-extension](https://github.com/ai-ecoverse/slicc-extension): the Chrome extension: lifts CORS, proxies the Chrome debugger, shows SLICC 7 in the side panel
- [sliccy-ai](https://github.com/ai-ecoverse/sliccy-ai): the Cloudflare Worker that serves `*.sliccy.ai`

**Commands.** In SLICC they have their usual names; most also install on macOS, Linux and Windows under names that don't shadow the host's own.

- [slicc-cdp](https://github.com/ai-ecoverse/slicc-cdp): `playwright-cli` and `curlwright`, browser automation over CDP, in Rust
- [slicc-jsh](https://github.com/ai-ecoverse/slicc-jsh): `node` and `jsh` for the kernel
- [slicc-serve](https://github.com/ai-ecoverse/slicc-serve): `serve` publishes a folder or a local server at a `sliccy.now` preview URL
- [slicc-audio](https://github.com/ai-ecoverse/slicc-audio): `say`, `hear`, `afplay` and `chime`
- [slicc-capture](https://github.com/ai-ecoverse/slicc-capture): `screencapture` for a screen, window or tab
- [slicc-clipboard](https://github.com/ai-ecoverse/slicc-clipboard): `pbcopy`, `pbpaste`, `xclip`, `xsel`, `wl-copy` and `wl-paste`
- [slicc-devices](https://github.com/ai-ecoverse/slicc-devices): serial, USB, HID and Bluetooth LE devices through the browser's device APIs
- [slicc-media](https://github.com/ai-ecoverse/slicc-media): `media` and `mediaprobe`, ffmpeg-style options over the browser's WebCodecs
- [slicc-open](https://github.com/ai-ecoverse/slicc-open): `open` and `xdg-open` for URLs, files and inline images
- [slicc-man](https://github.com/ai-ecoverse/slicc-man): `man`, `apropos` and `whatis`, reading the manual pages on [www.sliccy.com](https://www.sliccy.com/man/bash)
- [slicc-jerk](https://github.com/ai-ecoverse/slicc-jerk): `jerk` gets, lists, creates and drops OAuth tokens through each provider's own CLI
- [slicc-ortllama](https://github.com/ai-ecoverse/slicc-ortllama): a local ONNX model server with OpenAI-style APIs, in the browser or on a host
- [mcpcat](https://github.com/ai-ecoverse/mcpcat): a curl for MCP: call any MCP server from a shell, or serve a shell command as one

**Runtimes and libraries**

- [slicc-linux](https://github.com/ai-ecoverse/slicc-linux): runs Linux programs (aarch64, and x86-64 through box64) in unkernel, Linux compiled to WebAssembly
- [slicc-windows](https://github.com/ai-ecoverse/slicc-windows): runs Windows programs in Boxedwine, or Wine on box64
- [slicc-darwin](https://github.com/ai-ecoverse/slicc-darwin): runs macOS arm64 programs in kido, XNU compiled to WebAssembly
- [slicc-runtime](https://github.com/ai-ecoverse/slicc-runtime): what those three runtimes share: launcher protocol, page host, path mapping and network bridge
- [wasm-tailscale](https://github.com/ai-ecoverse/wasm-tailscale): Tailscale's browser client with SLICC's patches, so a tailnet can be SLICC's network
- [wasix-net](https://github.com/ai-ecoverse/wasix-net): loopback TCP sockets and an HTTP/1.1 client for Rust programs in the kernel
- [homescoop](https://github.com/ai-ecoverse/homescoop): Homebrew-style recipes that build the kernel's GNU tools and libraries as `@ai-ecoverse/wasm-*`

**Skills**

- [skills](https://github.com/ai-ecoverse/skills): agent skills for SLICC and other agents
- [gh-upskill](https://github.com/ai-ecoverse/gh-upskill): `upskill` installs Agent Skills from GitHub repositories, standalone or as a `gh` extension

**Shared configuration**

- [slicc-shared-web](https://github.com/ai-ecoverse/slicc-shared-web): the Renovate, Biome, TypeScript, lefthook and CI setup of SLICC's web repos
- [slicc-browsers](https://github.com/ai-ecoverse/slicc-browsers): the browser catalog, schemas and CDP guard tests that slicc-cli, slicc-cdp and the agent share

## 🛡️ Guardrails for coding agents

<p>
<a href="https://github.com/ai-ecoverse/ai-aligned-git"><img src="https://github.com/user-attachments/assets/38110bb1-c1d2-4e3d-ae58-2bebb18fe64c" width="190" alt="ai-aligned-git"></a>
<a href="https://github.com/ai-ecoverse/ai-aligned-gh"><img src="https://github.com/user-attachments/assets/969463fc-4276-4ed1-8e20-6fee8aafeb3c" width="190" alt="ai-aligned-gh"></a>
<a href="https://github.com/ai-ecoverse/ai-aligned-xcode"><img src="https://raw.githubusercontent.com/ai-ecoverse/ai-aligned-xcode/main/hero-banner.jpg" width="190" alt="ai-aligned-xcode"></a>
<a href="https://github.com/ai-ecoverse/ai-aligned-bq"><img src="https://raw.githubusercontent.com/ai-ecoverse/ai-aligned-bq/main/media/hero.jpg" width="190" alt="ai-aligned-bq"></a>
</p>

They sit on `PATH` and change nothing for humans: the agent runs the command it was always going to run.

- [ai-aligned-git](https://github.com/ai-ecoverse/ai-aligned-git): `git` that blocks `git add .` and `--no-verify` for agents and keeps AI commits attributed, with human sign-off
- [ai-aligned-gh](https://github.com/ai-ecoverse/ai-aligned-gh): `gh` whose actions show up as as-a-bot on behalf of you when an agent runs it
- [ai-aligned-xcode](https://github.com/ai-ecoverse/ai-aligned-xcode): `xcodebuild`, `xcrun` and `swift` that give parallel agents their own simulators and DerivedData
- [ai-aligned-zsh](https://github.com/ai-ecoverse/ai-aligned-zsh): runs the bash agents write without zsh-only errors when your login shell is zsh
- [ai-aligned-chrome](https://github.com/ai-ecoverse/ai-aligned-chrome): keeps Chrome for Testing and Chromium out of the macOS login keychain
- [ai-aligned-pkill](https://github.com/ai-ecoverse/ai-aligned-pkill): GNU-style `pkill` and `pgrep` on macOS that only signal the agent's own session
- [ai-aligned-bq](https://github.com/ai-ecoverse/ai-aligned-bq): `bq` with a mandatory dry run, a per-query byte cap and a daily budget
- [ai-aligned-wrangler](https://github.com/ai-ecoverse/ai-aligned-wrangler): sends agents that reach for `wrangler` to Cloudflare's new `cf` CLI
- [am-i-ai](https://github.com/ai-ecoverse/am-i-ai): the shell library the ai-aligned tools use to detect a coding agent
- [as-a-bot](https://github.com/ai-ecoverse/as-a-bot): the GitHub App token broker behind ai-aligned-gh, on Cloudflare Workers

## 🧩 bb plugins and pi extensions

- [bb-auggie](https://github.com/ai-ecoverse/bb-auggie): adds Augment Code's Auggie CLI to [bb](https://getbb.app) as an ACP provider
- [bb-droid](https://github.com/ai-ecoverse/bb-droid): adds Factory Droid to bb as an ACP provider
- [bb-gh-copilot](https://github.com/ai-ecoverse/bb-gh-copilot): adds GitHub Copilot CLI to bb as an ACP provider
- [bb-boat](https://github.com/ai-ecoverse/bb-boat): runs bb threads on [Boat](https://boat.dev) sandboxes (experimental)
- [bb-preservere](https://github.com/ai-ecoverse/bb-preservere): moves a thread to the next model in your chain when a content filter stops it
- [pi-audio](https://github.com/ai-ecoverse/pi-audio): speech-to-text, text-to-speech and realtime speech for pi plugins and slicc-agent
- [pi-durable-extras](https://github.com/ai-ecoverse/pi-durable-extras): idle watch, compact-on-idle and dreams for pi-durable, used by slicc-agent
- [pi-exit](https://github.com/ai-ecoverse/pi-exit): `/exit` for pi, as an alias for `/quit`

## 🧠 Models in the browser

<p>
<a href="https://github.com/ai-ecoverse/kev.js"><img src="https://raw.githubusercontent.com/ai-ecoverse/kev.js/main/docs/demo.png" width="300" alt="kev.js demo"></a>
<a href="https://github.com/ai-ecoverse/cua-s1.js"><img src="https://raw.githubusercontent.com/ai-ecoverse/cua-s1.js/main/docs/demo.png" width="300" alt="cua-s1.js demo"></a>
</p>

Nothing leaves the tab. Weights are on Hugging Face as [@ai-ecoverse](https://huggingface.co/ai-ecoverse).

- [kev.js](https://github.com/ai-ecoverse/kev.js): Kev decision models on WebGPU: yes/no, choice and rating questions about text or an image, with calibrated probabilities ([demo](https://ai-ecoverse.github.io/kev.js/))
- [jev-omni.js](https://github.com/ai-ecoverse/jev-omni.js): Jev-Omni, a Gemma 4 12B decision classifier, on WebGPU; text and images work, video and audio don't yet
- [cua-s1.js](https://github.com/ai-ecoverse/cua-s1.js): Cua's form-filling model, which decides which document values go into which form fields ([demo](https://ai-ecoverse.github.io/cua-s1.js/))
- [gpu-ask.js](https://github.com/ai-ecoverse/gpu-ask.js): turns an agent's free-text question into structured answer choices, with a 10 MB tagger ([demo](https://ai-ecoverse.github.io/gpu-ask.js/))
- [gpu-questions](https://github.com/ai-ecoverse/gpu-questions): the training code for gpu-ask.js
- [decision-vision-bench](https://github.com/ai-ecoverse/decision-vision-bench): kev.js, cua-s1.js and jev-omni.js compared on one set of image and text decisions
- [models](https://github.com/ai-ecoverse/models): the recipes that convert and check the ONNX models we publish

## 🛠️ Developer tools

<p>
<a href="https://github.com/ai-ecoverse/yolo"><img src="https://raw.githubusercontent.com/ai-ecoverse/yolo/main/hero-banner.jpg" width="190" alt="yolo"></a>
<a href="https://github.com/ai-ecoverse/gh-workflow-peek"><img src="https://github.com/user-attachments/assets/451a28c1-ccb5-4bae-bb16-b94b45f9cebf" width="190" alt="gh-workflow-peek"></a>
<a href="https://github.com/ai-ecoverse/gh-reaper"><img src="https://raw.githubusercontent.com/ai-ecoverse/gh-reaper/main/hero-banner.jpg" width="190" alt="gh-reaper"></a>
<a href="https://github.com/ai-ecoverse/gh-monday"><img src="https://raw.githubusercontent.com/ai-ecoverse/gh-monday/main/hero-banner.jpg" width="190" alt="gh-monday"></a>
</p>

- [yolo](https://github.com/ai-ecoverse/yolo): starts Claude, Codex, Cursor, Gemini and other agent CLIs with their bypass flags, optionally in an isolated git worktree
- [gh-workflow-peek](https://github.com/ai-ecoverse/gh-workflow-peek): `gh` extension that shows the errors in GitHub Actions logs, most severe first
- [gh-reaper](https://github.com/ai-ecoverse/gh-reaper): `gh` extension that finds stale git worktrees by age and size, and reaps them
- [gh-monday](https://github.com/ai-ecoverse/gh-monday): `gh` extension for ranked Monday-morning GitHub triage
- [boy-scout](https://github.com/ai-ecoverse/boy-scout): GitHub Action: touch a file on a tech-debt list and pay its debt down in the same PR
- [vibe-coded-badge-action](https://github.com/ai-ecoverse/vibe-coded-badge-action): GitHub Action that badges how much of a repository's history AI tools wrote
- [x927](https://github.com/ai-ecoverse/x927): compiles one Agent Plugins `plugin.json` into Claude Code, Cursor, Codex and Tessl manifests
- [google-cloud-github-runner](https://github.com/ai-ecoverse/google-cloud-github-runner): fork of Cyclenerd's ephemeral self-hosted GitHub Actions runners on Google Cloud
- [playwright-k8s-sandbox](https://github.com/ai-ecoverse/playwright-k8s-sandbox): Kubernetes proxy that gives each agent pod its own Playwright sandbox

## 📦 More

- [mcpecrets](https://github.com/ai-ecoverse/mcpecrets): MCP secrets manager on Cloudflare Workers that keeps secrets as GitHub Actions secrets
- [comet](https://github.com/ai-ecoverse/comet): SLICC skill that analyzes websites and generates visual HTML reports
- [Crest](https://github.com/ai-ecoverse/Crest): fork of [Crest](https://crestbrowser.com), an open source browser for Mac, iPhone and iPad
- [snowflake](https://github.com/ai-ecoverse/snowflake): template for bespoke Edge Delivery Services sites
- [hot-glue](https://github.com/ai-ecoverse/hot-glue): a macro expander for WebAssembly, written in WebAssembly
- [go-optel](https://github.com/ai-ecoverse/go-optel): dependency-free Go client for helix-rum-js operational telemetry, used by slicc-cli
- [mio](https://github.com/ai-ecoverse/mio): fork of Rust's mio with WASIX support

## 🗄️ Archived

Read-only:

- [slicc](https://github.com/ai-ecoverse/slicc): SLICC 6; its last release is [v6.264.0](https://github.com/ai-ecoverse/slicc/releases/tag/v6.264.0). Use [SLICC 7](#-slicc-7)
- [slicc-node](https://github.com/ai-ecoverse/slicc-node): SLICC's local proxy for Node, split out of SLICC 6. Use [slicc-cli](https://github.com/ai-ecoverse/slicc-cli)
- [slicc-swift](https://github.com/ai-ecoverse/slicc-swift): SLICC's local proxy in Swift, split out of SLICC 6. Use [slicc-cli](https://github.com/ai-ecoverse/slicc-cli)
- [fnox](https://github.com/ai-ecoverse/fnox): SLICC's patched fnox secret manager. Now `@ai-ecoverse/wasi-fnox`, built in [homescoop](https://github.com/ai-ecoverse/homescoop)
- [fnox-build](https://github.com/ai-ecoverse/fnox-build): native, signed builds of that fnox. Replaced by homescoop
- [fx-proxy](https://github.com/ai-ecoverse/fx-proxy): an OpenAI Responses API in front of the fx coding agent, on edge runtimes
- [military-grade-claude](https://github.com/ai-ecoverse/military-grade-claude): military-themed spinner verbs for Claude Code, honorably discharged
- [pi-grok](https://github.com/ai-ecoverse/pi-grok): a Grok Build provider for pi. Use [stnly/pi-grok](https://github.com/stnly/pi-grok)

Licenses, issues and pull requests: see each repository.
