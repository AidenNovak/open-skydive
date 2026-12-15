# open-skydive

> **开源版 Skydive —— 把实时桌面 AI 的「国内网络延迟」和「价格」一起打下来。**
>
> *Open-source real-time voice & vision desktop AI — built to break both the latency wall and the $500/mo price wall.*

An open-source, cross-platform, native real-time computer-use interface engineered for **direct low-latency access (especially in China)** and **drastically lower cost**, powered by a shared Rust core, native OS shells, and pluggable domestic/global models (defaulting to **StepFun Realtime + DeepSeek-V4.1-Flash**).

## Vision

Traditional computer-use agents rely on slow, turn-based screenshot-and-wait loops. **open-skydive** aims to bring **full-duplex, sub-second, human-in-the-loop desktop control** to everyone:

- **Continuous Audio-Visual Streaming** — Talk naturally while the agent watches your screen in real time, interrupts cleanly, and acts without waiting for turn-based roundtrips.
- **Hybrid Perception & Execution** — Combine live vision with native Accessibility Trees (`AXUIElement` / UIA / AT-SPI), browser CDP, and MCP/CLI tools for higher accuracy and lower token burn.
- **Transparent Click-Through Overlay** — Live on-screen highlights, circles, arrows, and HUD annotations drawn directly over any app without stealing focus.
- **Instant Human Priority & Safety** — Move your mouse or press `Esc` twice to take over immediately; local deterministic guardrails pause before destructive or sensitive actions.
- **BYOK & Local-First** — Pluggable model backends (Gemini Live API, OpenAI Realtime / GPT-6.1 Terra, Anthropic, and local open-source stacks like Qwen3-Omni / MiniCPM-o / UI-TARS / Qwen3-VL).
- **Cross-Platform & Unrestricted** — Targeting macOS, Windows, and Linux with no geo-blocks or $500/mo paywalls.

## Architecture & Research

- **Shared Core (Rust + UniFFI)**: Full-duplex orchestration, frame-diff gating, safety guardrails, and pluggable providers compiled directly into native apps via UniFFI (Swift & C# bindings).
- **Native Clients**:
  - **macOS**: Swift + AppKit + SwiftUI (`ScreenCaptureKit`, `AVAudioEngine`, click-through `NSWindow` overlay, `CGEvent` / `CGEventTap`, `AXUIElement`).
  - **Windows**: C# (.NET NativeAOT + WinUI 3 + CsWin32) (`Windows.Graphics.Capture`, WASAPI, Layered click-through overlay, `SendInput` / low-level hooks, UI Automation).
- **Default Dual-Brain Providers (Pluggable)**:
  - **System 1 (Realtime Voice & Steering)**: StepFun Realtime API (`StepAudio` full-duplex WebSocket).
  - **System 2 (Vision & Computer Use)**: DeepSeek-V4.1-Flash-1214 (`deepseek-flash`, OSWorld V2.1 83.3%, parallel tool calls).

See [docs/architecture.md](docs/architecture.md) for the full system blueprint and [docs/research.md](docs/research.md) for the technical teardown of OpenAI Skydive and 2026 alternatives.

## Status

🚧 **Early Research & Architecture Phase** — Stay tuned as we lock in the core stack and ship MVP v0.1.

## License

MIT
