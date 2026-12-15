# open-skydive 架构设计文档 (v0.1)

> 核心定位：开源、跨平台（原生客户端）、全双工实时音视频交互的桌面 Computer Use 引擎。

---

## 1. 总体架构总览

采用 **「共享 Rust 引擎 + UniFFI 嵌入式原生壳 + 快慢双脑云端协同」** 架构：

- **共享核心（Rust）**：统一封装音视频流管道、帧差门控、快慢双脑状态机、Pluggable Provider、安全闸门与动作调度，编译为静态/动态库，通过 **UniFFI** 自动生成 **Swift** 与 **C# (`uniffi-bindgen-cs`)** 原生绑定，单包分发、零守护进程管理、微秒级跨边界调用。
- **macOS 原生壳（Swift + AppKit + SwiftUI）**：原生接入 `ScreenCaptureKit`、`AVAudioEngine` (VoiceProcessingIO 回声消除)、`NSWindow` 透明穿透覆盖层、`CGEvent` / `CGEventTap` 键鼠注入与夺权、`AXUIElement` 无障碍树。
- **Windows 原生壳（C# .NET NativeAOT + WinUI 3 + CsWin32）**：原生接入 `Windows.Graphics.Capture` (WGC)、WASAPI 音频、Win32 透明置顶穿透覆盖层 (`WS_EX_LAYERED | WS_EX_TRANSPARENT | WS_EX_TOPMOST`)、`SendInput` / `SetWindowsHookEx` 夺权、`UI Automation` (UIA)。
- **默认双脑模型组合（全插件化可替换）**：
  - **System 1（实时全双工语音交互脑）**：**StepFun Realtime API**（`StepAudio 2.5 / 3 Realtime`，持久化 WebSocket 全双工语音、自动 VAD、真人级打断、Think-While-Speaking、异步 Function Calling）。
  - **System 2（视觉理解与 Computer Use 执行脑）**：**DeepSeek-V4.1-Flash-1214**（API Model ID: `deepseek-flash`，2026-12-14 最新 checkpoint，**OSWorld V2.1 83.3%**，552B MoE 仅激活 8B/16B、支持原生桌面 Computer Use、并行 Tool Calls、1M 上下文 + FP4 KV Cache 极低长程成本）。

```mermaid
flowchart TB
    subgraph NativeShell["各平台原生客户端壳 (Swift macOS / C# WinUI 3 Windows)"]
        CAP["屏幕捕获<br/>ScreenCaptureKit / WGC"]
        AUD["全双工音频 + AEC<br/>AVAudioEngine / WASAPI"]
        OVL["透明穿透覆盖层<br/>NSWindow / Win32 Layered"]
        HID["键鼠注入 + 物理夺权监听<br/>CGEventTap / SetWindowsHookEx"]
        AX["语义控件树<br/>AXUIElement / UI Automation"]
    end

    subgraph FFI["UniFFI 嵌入式绑定层 (零拷贝 / C ABI)"]
        BRIDGE["PlatformHost Callback Interface<br/>+ SkydiveEngine Handle"]
    end

    subgraph RustCore["共享 Rust 核心引擎 (crates/*)"]
        GATE["帧差门控 & 环形缓冲<br/>(FrameDiff + Adaptive FPS)"]
        ORCH["双脑协调状态机<br/>(Session / Barge-in / Cancel Token)"]
        S1["System 1: RealtimeProvider<br/>(默认: StepFun Realtime WS)"]
        S2["System 2: ComputerUseProvider<br/>(默认: DeepSeek-V4.1-Flash-1214)"]
        HYBRID["混合执行路由<br/>(AX/UIA + Vision Grounding + MCP)"]
        GUARD["本地安全护栏<br/>(高危确认 / 敏感应用黑名单 / 审计)"]
    end

    CAP --> BRIDGE
    AUD --> BRIDGE
    AX --> BRIDGE
    HID -.->|"物理键鼠夺权 <5ms"| BRIDGE

    BRIDGE --> GATE
    BRIDGE --> ORCH
    GATE -->|"关键帧 / 按需抓帧"| S2
    ORCH <-->|"双向 PCM 音频 + 异步工具调用"| S1
    S1 -->|"dispatch_task / steer / cancel / annotate"| ORCH
    ORCH <-->|"并行 Tool Calls + 屏幕状态闭环"| S2
    S2 --> HYBRID
    HYBRID --> GUARD
    GUARD -->|"点击/输入/快捷键 + Overlay 绘制指令"| BRIDGE
    BRIDGE --> HID
    BRIDGE --> OVL
```

---

## 2. 快慢双脑协同协议（StepFun Realtime + DeepSeek Flash）

这是 `open-skydive` 在不依赖 OpenAI 私有 `/realtime/sd` 端点的前提下，实现媲美 Skydive 体验的核心机制：

### 2.1 分工边界
| 角色 | 默认引擎 | 职责 | 延迟目标 |
|---|---|---|---|
| **System 1（嘴与耳 + 调度中枢）** | StepFun Realtime (`StepAudio Realtime` WS) | 全双工语音收发、VAD、实时打断（Barge-in）、理解用户意图与纠偏指令、异步反馈执行进度、管理屏幕口头提示 | 首包语音 < 300ms |
| **System 2（眼与手 + 规划执行）** | DeepSeek-V4.1-Flash-1214 (`deepseek-flash`) | 解析实时桌面帧 + AX/UIA 摘要、像素级坐标定位、并行 Tool Calls 批量下发动作与屏幕标注 | 单轮 < 1.2s，支持多动作并行连发 |

### 2.2 端到端实时交互闭环
1. **边听边动（Non-blocking Dispatch）**：
   - 用户按下 `Ctrl+Space` 并说话：「帮我把桌面上那个报价表打开，把第三列汇总一下」。
   - StepFun Realtime 收到语音后，通过 **异步 Function Calling** 立刻派发 `execute_desktop_task(goal, urgency)`，同时口头回应用户（「好，我先打开报价表」），**不阻塞语音通道**。
2. **高速视觉闭环（Vision + Parallel Actions）**：
   - Rust `ComputerUseLoop` 从环形缓冲拉取最新屏幕帧（带自适应缩放与帧差去重）+ 当前焦点窗口轻量 AX/UIA 控件摘要，连同 KV-cache 友好格式的上下文发给 `deepseek-flash`。
   - `deepseek-flash` 返回 **并行动作批次**（如：`annotate_circle(x, y)` → `double_click(x, y)`）并立即由原生壳执行。
3. **中途语音纠偏（Mid-Flight Steering）**：
   - 执行期间用户插话：「不对，点右边那个 2026 版的！」。
   - StepFun Realtime 瞬间触发打断并调用 `steer_active_task(instruction)`。
   - Rust 引擎通过 `CancellationToken` **立刻清空尚未执行的动作队列**，将新纠偏指令与当前最新屏幕帧注入 `deepseek-flash` 的当前会话上下文，毫秒级转向。
4. **物理夺权（Instant Human Takeover）**：
   - 原生壳给所有 AI 注入的键鼠事件打标（macOS: `eventSourceUserData = 0x534B5944`；Windows: `dwExtraInfo = 0x534B5944` + `LLMHF_INJECTED`）。
   - 一旦底层 Hook 捕获到**无 AI 标记的物理鼠标移动（超过防抖阈值如 6px）或任意物理按键**，5ms 内冻结动作队列、清除临时准星、上报 `user_took_over` 事件给 System 1（让模型知道「用户接管了，暂停操作等待新指令」）。
5. **屏幕透明标注（Overlay Protocol）**：
   - 支持统一绘制原语：`Circle`、`HighlightBox`、`Arrow`、`CursorGhost`、`ToastHUD`、`ConfirmModal`。
   - 默认全屏 `click-through`；仅在弹出高危操作确认框（如删除文件、发送邮件、支付确认）时局部开启命中测试。

---

## 3. 原生壳统一契约 (`PlatformHost` FFI Trait)

macOS (Swift) 与 Windows (C#) 仅需实现 **5 个精简原生接口**，全部业务逻辑零重复：

```rust
// crates/skydive-ffi/src/host.rs (概念契约，通过 #[uniffi::export(callback_interface)] 暴露)

pub trait PlatformHost: Send + Sync {
    // 1. 屏幕捕获：开启/停止流，帧通过 engine.push_video_frame(...) 推入 Rust
    fn start_screen_capture(&self, config: CaptureConfig) -> Result<(), HostError>;
    fn stop_screen_capture(&self);

    // 2. 全双工音频：麦克风 PCM 上行 -> engine.push_audio_chunk(...)；下行播音
    fn start_audio_io(&self, config: AudioConfig) -> Result<(), HostError>;
    fn play_audio_chunk(&self, pcm16: Vec<u8>);
    fn clear_audio_playback(&self); // 打断时瞬间清空播放缓冲

    // 3. 动作注入（全部打上 AI 合成标记，避免触发物理夺权误报）
    fn execute_action(&self, action: DesktopAction) -> Result<(), HostError>;

    // 4. 透明覆盖层渲染
    fn render_overlay(&self, ops: Vec<OverlayOp>);

    // 5. 语义感知（获取当前焦点窗口与可交互控件树摘要）
    fn query_accessibility_tree(&self, max_depth: u32) -> Option<AccessibilitySnapshot>;
}
```

---

## 4. Monorepo 仓库目录规划

```text
open-skydive/
├── Cargo.toml                         # Rust Workspace 根配置
├── crates/
│   ├── skydive-protocol/              # 共享数据结构：DesktopAction, OverlayOp, SafetyEvent, ProviderConfig
│   ├── skydive-core/                  # 核心引擎：帧差门控、双脑协调状态机、取消令牌、安全护栏、会话记忆
│   ├── skydive-providers/             # 可插拔模型层
│   │   ├── realtime/
│   │   │   ├── stepfun.rs             # [MVP 默认] StepFun Realtime WebSocket 适配器
│   │   │   ├── openai.rs              # OpenAI Realtime API 适配器
│   │   │   └── gemini_live.rs         # Gemini 4 Live API 适配器
│   │   └── computer_use/
│   │       ├── deepseek_flash.rs      # [MVP 默认] DeepSeek-V4.1-Flash-1214 (deepseek-flash) 适配器
│   │       ├── openai_terra.rs        # OpenAI GPT-6.1 Terra Responses API 适配器
│   │       └── local_vlm.rs           # OpenAI-compatible 本地 VLM (UI-TARS / Qwen3-VL / vLLM)
│   ├── skydive-tools/                 # 混合执行工具：MCP Client、CDP 浏览器桥、安全 Shell
│   ├── skydive-ffi/                   # UniFFI 导出层 (Swift + C# uniffi-bindgen-cs)
│   └── skydive-cli/                   # 纯 Rust 无头测试工具 (方便不启动 GUI 直接压测双脑延迟与动作链路)
├── apps/
│   ├── macos/                         # 原生 Swift Package / Xcode App (AppKit + SwiftUI)
│   │   └── Sources/OpenSkydive/
│   │       ├── Capture/               # ScreenCaptureKit (SCStream)
│   │       ├── Audio/                 # AVAudioEngine + VoiceProcessingIO
│   │       ├── Input/                 # CGEvent 注入 + CGEventTap 物理夺权 + 全局快捷键
│   │       ├── Overlay/               # NSWindow 透明穿透画布 + 悬浮 HUD + 高危确认窗
│   │       ├── Accessibility/         # AXUIElement 树提取
│   │       └── Bridge/                # UniFFI Swift 绑定接入
│   └── windows/                       # 原生 C# (.NET + WinUI 3 + CsWin32)
│       └── OpenSkydive.Windows/
│           ├── Capture/               # Windows.Graphics.Capture (WGC)
│           ├── Audio/                 # WASAPI 全双工 + AEC
│           ├── Input/                 # SendInput + WH_MOUSE_LL/WH_KEYBOARD_LL 夺权
│           ├── Overlay/               # Win32 Layered/Transparent Topmost + WinUI 3 HUD
│           ├── Accessibility/         # UI Automation (IUIAutomation)
│           └── Bridge/                # uniffi-bindgen-cs 绑定接入
├── scripts/
│   ├── build-macos-ffi.sh             # 编译 Rust -> XCFramework + 生成 Swift 绑定
│   └── build-windows-ffi.ps1          # 编译 Rust -> skydive_ffi.dll + 生成 C# 绑定
└── docs/
    ├── research.md
    └── architecture.md
```

---

## 5. 分阶段里程碑（MVP → V1.0）

| 阶段 | 目标 | 关键交付物 |
|---|---|---|
| **M0：骨架与双脑打通** | 跑通 Rust Workspace + `skydive-cli` 双脑闭环 | `skydive-protocol`、`skydive-core`、`StepFun Realtime` + `DeepSeek Flash` 适配器、CLI 端到端语音+视觉测试 |
| **M1：macOS 原生 MVP** | 在本机 Mac 上达到 Skydive 核心交互体验 | `skydive-ffi` Swift 绑定 + macOS 原生 App（`Ctrl+Space` 唤醒、实时语音、透明画圈、高速点击、物理移动鼠标秒级夺权） |
| **M2：Windows 原生对等** | 跨平台首发，补齐 OpenAI Skydive 空白 | `uniffi-bindgen-cs` C# 绑定 + WinUI 3 原生 App（WGC + WASAPI + Layered Overlay + SendInput 夺权 + UIA） |
| **M3：混合加速与安全增强** | 超越纯视觉 CUA 的速度与稳定性 | AX/UIA 语义直达、浏览器 CDP/MCP 集成、动作连发（Action Bursting）、可配置敏感应用黑名单与确认浮窗 |
| **M4：生态扩展** | 多模型自由切换与本地隐私模式 | 接入 Gemini 4 Live / OpenAI Realtime / 本地 `MiniCPM-o` + `Qwen3-VL` |
