# Open-Skydive 技术调研与替代方案报告

> 调研时间：2026-12-15（OpenAI Skydive 于 2026-12-14 正式发布）

---

## 1. OpenAI Skydive 产品与核心细节全貌

### 1.1 背景与起源
- **发布时间**：2026 年 12 月 14 日，集成在 **ChatGPT macOS 桌面客户端** 中。
- **团队渊源**：由前 Apple Shortcuts（原 Workflow）联合创始人 **Ari Weinstein** 与 **Conrad Kramer** 领衔。他们于 2023 年创立 *Software Applications Incorporated* 并开发了 Mac 悬浮自然语言桌面助手 **Sky**；2025 年 10 月被 OpenAI 收购后，该团队负责 OpenAI 的 Frontier Interfaces 方向，Skydive 即是 *Sky* 与 OpenAI 实时多模态模型的融合产物。

### 1.2 核心功能与交互体验
| 维度 | Skydive 细节 |
|---|---|
| **核心形态** | 实时音视频流驱动的桌面操控界面（Real-time Computer Use），打破传统「截屏 → 思考 → 点击 → 等待」的串行慢循环 |
| **唤醒与控制快捷键** | 默认 `Control + Space` 唤起；`Command + D` 切换输入/交互模式；双击 `Escape` 立即终止 |
| **人机协同与夺权** | **人类绝对优先**：用户只要物理移动鼠标或敲击键盘，AI 立刻让出控制权；支持边做边语音打断纠偏（例如「不对，点旁边那个」「把这个圈出来」） |
| **屏幕覆盖层与标注** | 内置 `DesktopControl.DesktopDrawingOverlay`，可直接在任意应用上方绘制高亮框、圆圈、箭头、简单草图、实时状态/进度 HUD |
| **典型演示场景** | Adobe Illustrator 实时辅助绘图与改稿、Excel/Gmail/Calendar/Preview 跨应用语音协同、2048 等高速 UI 游戏、Photo Booth 互动 |
| **性能表现** | 响应速度较旧版截屏式 Computer Use 快 **17×（Default）~ 26×（Fastest）**；Fastest 模式峰值可达 **>300 次点击/分钟（~5次/秒）**；OSWorld 2.1 平均耗时从 **11 分钟降至 ~2 分钟**（~5.5× 提速），且任务准确率无下降（GPT-6.1 Terra 约 74.2%） |
| **订阅与配额限制** | 仅向 **ChatGPT Pro** 与 **Business Premium** 开放（与 ChatGPT/Codex 共享额度）：<br>- **Default 档**：Pro 500 满额约 **25 小时/周**<br>- **Fastest 档**（Pro 500 独占）：满额仅 **2.7 小时/周**（配额消耗约为 Default 的 **9.26×**） |
| **平台与地区限制** | 首发仅支持 **macOS（Apple Silicon 优先）**，Windows 尚未上线；因合规限制，**排除 EEA（欧盟）、英国与瑞士** |
| **安全与隐私机制** | 实时同步安全护栏：涉及删除文件、发送外部消息等高危动作前自动暂停并提示 `"Checking this action for safety"` 请求确认；默认不保存原始屏幕视频与麦克风音频，也不用于训练（触发安全告警时保留文本摘要/操作日志约 30 天） |

---

## 2. Skydive 背后的核心技术架构拆解

综合 OpenAI 官方技术披露、GPT-6.1 Terra System Card 以及开发者对 ChatGPT macOS 客户端二进制的逆向分析，Skydive 的端到端链路如下：

```mermaid
flowchart LR
    subgraph Client["macOS 本地客户端 (Swift / AppKit)"]
        SC["ScreenCaptureKit<br/>(实时屏幕 H.264 + 麦克风音频)"]
        HID["CGEvent 注入引擎<br/>+ 物理键鼠夺权监听"]
        OVL["NSWindow 透明穿透层<br/>(DesktopDrawingOverlay)"]
    end

    subgraph Transport["超低延迟传输层"]
        RTC["LiveKitWebRTC.framework<br/>(WebRTC 音视频轨 + DataChannel)"]
    end

    subgraph Cloud["OpenAI 实时推理后端 (/realtime/sd)"]
        KV["持久化流式 KV Cache<br/>(交错视频帧 + 音频 Token 流)"]
        MDL["GPT-6.1 Terra 实时变体<br/>(全双工感知 + 推理 + 动作输出)"]
        SAFE["同步安全审查栈<br/>(高危动作拦截/暂停)"]
    end

    SC -->|"持续视频流 + 音频流"| RTC
    RTC -->|"双向低延迟连接"| KV
    KV --> MDL
    MDL --> SAFE
    SAFE -->|"动作指令 / 语音回复 / 绘制指令 / 打断计数"| RTC
    RTC --> HID
    RTC --> OVL
    HID -.->|"物理移动鼠标立即中断"| RTC
```

### 2.1 四大关键技术模块
1. **底层采集：`ScreenCaptureKit` (`SCStream`)**
   - 直接调用 macOS 原生硬件加速采集 API，同时低开销捕获屏幕帧与音频流，避免传统 `CGWindowListCreateImage` 截屏 + PNG 编码带来的数百毫秒延迟与 CPU 飙升。
2. **传输协议：`LiveKitWebRTC.framework` → `/realtime/sd`**
   - 放弃传统 REST 轮询或普通 WebSocket 传图，改用 **WebRTC**：
     - 视频轨传输实时 H.264 压缩桌面流（自适应帧率/码率，画面静止时极省带宽）；
     - 音频轨实现全双工双向语音（支持实时打断 / Barge-in 与背景人声过滤）；
     - DataChannel 毫秒级下发结构化鼠标/键盘动作、绘制标注指令以及内部 steering/interruption 计数器。
3. **模型与推理：`GPT-6.1 Terra` + 流式多模态 KV Cache**
   - **选型逻辑**：没有使用最重的旗舰推理模型（GPT-6 Astra / 6.1 Sol），而是选用中量级高吞吐视觉与 CUA 特化模型 **GPT-6.1 Terra**（1.05M 上下文、标准 API 价 $1/M in & $5/M out、支持 `reasoning.effort` 从 `none` 到 `max` 动态调节）。
   - **范式跃迁**：将连续视频帧 Token 与原始音频 Token 沿时间轴**交错注入同一个持久化 KV Cache**，使模型具备连续的「时间感」与动态画面反馈——甚至在用户还没说完话时，就已经开始执行第一步操作。
   - **Fastest 档为何贵 9.26×？**：核心来自更高的视觉抽帧率（FPS）+ 更高分辨率切片 + 更激进的低延迟推理资源/解码配置，换取 5 次/秒的动作吞吐。
4. **执行与叠加层：原生 OS Hooks**
   - 通过 macOS Accessibility 权限 + `CGEvent` 注入鼠标移动、点击、拖拽、滚轮与键盘事件；
   - 通过无边框、透明且设置 `ignoresMouseEvents = true` 的顶层 `NSWindow` 渲染视觉引导与标注，不抢焦点、不阻挡底层应用交互；
   - 通过底层事件监听区分「物理输入」与「合成输入」，实现零延迟人类接管。

### 2.2 为什么 Skydive 能比传统 Computer Use 快 17×~26×？
传统 CUA（如早期 Operator / Claude Computer Use）慢的 5 个根因都被 Skydive 逐一击穿：
1. **截屏与上传开销**（PNG 编码 + Base64 + HTTP RTT ~500ms+）→ WebRTC 硬件编码 H.264 连续流；
2. **上下文重复 Prefill**（每轮重传历史多张大图）→ 长连接流式 KV Cache 增量更新；
3. **严格串行循环**（ASR 等说完 → LLM 深度 CoT → 单步点击 → sleep 1s → 再截屏）→ 全双工并行（边听、边看、边动）；
4. **大模型做小动作**（每次点击都走重思考）→ 快速中模型 + 极低单步 reasoning budget；
5. **单步阻塞确认** → 连续动作流式发射（burst execution）。

---

## 3. 底层技术栈与 2026 替代方案全景调研

要把 `open-skydive` 做出来，核心难点在于：**开源生态里目前还没有一个像 OpenAI 内部 `GPT-6.1 Terra (/realtime/sd)` 那样同时做到「全双工原生音视频流 + 毫秒级像素级 GUI 操控」的单一现成模型**。

但 2026 年的组件生态已经足够成熟，我们可以通过**分层组合**来逼近甚至在特定维度超越 Skydive。

### 3.1 大脑 / 模型层替代方案对比

| 路线 | 代表模型 / API | 核心能力与延迟 | 优势 | 短板 / 挑战 |
|---|---|---|---|---|
| **方案 A：Gemini Live API（商用最强全双工直通）** | `gemini-4-live` + `gemini-4-hydrogen` (Computer Use) | 原生双向音频 + 连续屏幕/视频帧流；TTFA 低至 **0.39s**；支持 `NON_BLOCKING` 异步工具调用、`Proactive Video` 主动纠错、动态 `thinking_level` | 最接近 Skydive 的原生全双工音视频交互体验；官方兼容 LiveKit | 闭源 API，按量付费；细粒度高 FPS 像素点击仍需配合 CUA 工具或本地定位 |
| **方案 B：OpenAI 公开 API 双脑组合** | `gpt-realtime-2` (WebRTC 语音/视觉) + `gpt-6.1-terra` (Responses API Computer Use) | Realtime WebRTC 负责低延迟语音与屏幕理解；Terra 负责高精度 GUI 动作（$1/$5 per M，OSWorld 2.1 ~74.2%） | 动作精度直接对齐 Skydive 底座，开发门槛低 | 公开 API 尚未开放 `/realtime/sd` 原生融合端点，双脑间存在一次调度 RTT |
| **方案 C：开源全双工 Omni 模型（全本地/自托管）** | **Qwen3-Omni** (Thinker-Talker MoE, `vLLM-Omni`) / **MiniCPM-o 4.5** (Omni-Flow, Apple Silicon / `llama.cpp-omni`) | Qwen3-Omni 首包音频延迟 **~234ms**；MiniCPM-o 4.5 原生支持端侧全双工「边看边听边说」 | 100% 开源可控、数据不出本地、无月费与地区限制 | 通用 Omni 模型的细粒度 GUI 坐标定位（Grounding）准确率弱于专用 CUA 模型，需外挂定位器 |
| **方案 D：开源专用 GUI Grounding / CUA 模型** | **UI-TARS-2 / 1.5** (W4A8 ~2.5s/轮)、**OpenCUA (7B/32B/72B)**、**Qwen3-VL-8B + EGM** (~737ms/次定位) | 专精桌面像素级坐标定位与操作序列规划 | 开源 GUI 点击精度极高；8B 级模型可跑在本地或单卡实现亚秒级定位 | 本身不是全双工语音/视频流模型，需要上游编排层驱动 |
| **方案 E：前沿学术架构（DuplexOmni / Cadence / AOI）** | 2026 ArXiv: *DuplexOmni*、*Cadence*、*AOI* | **Interaction Layer（全双工快脑）** 与 **Thinking/Action Layer（异步深脑）** 解耦；帧差关键帧抽样减少 80%+ 无效视觉 Token | 工程化最清晰的开源范式，兼顾超低延迟交互与复杂长程任务 | 需要自研中间调度状态机与事件总线 |

### 3.2 采集与传输层替代方案
- **屏幕采集（跨平台零拷贝优先）**：
  - **macOS**：`ScreenCaptureKit` (`SCStream`) — 与 Skydive 同款原生 API。
  - **Windows**：`Windows.Graphics.Capture` (WGC) 或 DXGI Desktop Duplication API（OpenAI 尚未支持，这是 `open-skydive` 的巨大先发优势）。
  - **Linux**：PipeWire + xdg-desktop-portal（兼容 Wayland & X11）。
- **传输协议**：
  - **远程推理场景**：**LiveKit (WebRTC)** + **Pipecat**（与 Skydive 同源的 WebRTC 架构，自带回声消除、抖动缓冲、DataChannel）。
  - **本机直连场景（比 Skydive 更低延迟）**：当 `open-skydive` 客户端直连 API 或本地推理引擎时，**不需要绕一层外部 SFU**——客户端直接通过本机内存环形缓冲（Ring Buffer）做帧差检测（Frame Diff），仅在画面发生变化时推送关键帧，大幅降低带宽、延迟与 Token 账单。

### 3.3 OS 执行与感知层：比 Skydive 更聪明的「混合执行（Hybrid）」
Skydive 为了泛化能力高度依赖纯视觉（Pixel-only），但纯视觉在密集文本/列表/复杂 IDE 里既耗 Token 又容易点偏。`open-skydive` 可以采用 **三层混合执行架构**：
1. **语义层（极速 + 零幻觉）**：
   - macOS `AXUIElement` / Windows UI Automation (UIA) / Linux AT-SPI 获取当前焦点窗口的轻量控件树；
   - 浏览器通过 CDP / 扩展直接定位 DOM；
   - 系统任务直接走 MCP / AppleScript / Shell（毫秒级完成，免去几十次盲点）。
2. **视觉快速定位层（兜底通用）**：
   - 当遇到无障碍树缺失的软件（Photoshop/Illustrator 画布、游戏、远程桌面、自绘 Electron/Canvas）时，无缝回落到轻量视觉 Grounding（如本地 `Qwen3-VL-8B` / `UI-TARS` / 云端 CUA）。
3. **动作与安全层**：
   - 动作注入：macOS `CGEvent` / Windows `SendInput` / Linux `uinput`（Rust `enigo` 或原生 FFI）；
   - **瞬间夺权机制**：macOS `CGEventTap` 监听全局物理 HID 事件，通过给 AI 合成事件打标（`eventSourceUserData`），一旦检测到**非 AI 标记的物理鼠标移动或按键**，10ms 内触发中断信号、冻结动作队列、通知模型 `user_interrupted`；
   - **透明标注覆盖层**：Swift `NSWindow`（macOS）或 Rust + Tauri 透明无边框置顶穿透窗口（跨平台），支持绘制圆圈、准星、路径轨迹、实时思考气泡与高危确认浮窗。

---

## 4. `open-skydive` 的三条落地架构路线建议

### 路线一：极速 MVP 路线 ——「Gemini Live / Realtime + 混合本地执行」（推荐首发）
> 目标：1~2 周做出体验最接近 Skydive、甚至跨平台可用的开源版本。

```mermaid
flowchart TB
    User["用户语音 + 桌面画面"] --> App["Open-Skydive 桌面端<br/>(macOS Swift / 跨平台 Tauri+Rust)"]
    App -->|"实时音频 + 动态抽帧(1-5 FPS)"| Live["全双工语音视觉大脑<br/>(Gemini 4 Live / OpenAI Realtime)"]
    Live -->|"NON_BLOCKING 工具调用 + 语音反馈 + Overlay 标注"| Router["本地混合执行路由器"]
    Router -->|"常规 App/表单"| AX["Accessibility 控件树 / CDP / MCP<br/>(10-50ms 极速直达)"]
    Router -->|"画布/游戏/无 AX 元素"| Ground["快速视觉定位器<br/>(GPT-6.1 Terra / Qwen3-VL-8B)"]
    AX --> Guard["本地安全闸门 + 物理键鼠夺权"]
    Ground --> Guard
    Guard --> OS["OS 键鼠注入 + 透明覆盖层绘制"]
```

- **核心亮点**：
  - 完整复刻 Skydive 的核心魔法：**边说话边看屏边操作 + 实时打断 + 屏幕画圈标注 + 移动鼠标即刻夺权**；
  - 引入 **帧差门控（Frame-Diff Gating）**：静止画面降频到 0.2 FPS，操作期间自动升频到 2~5 FPS，Token 成本压低 **5~10×**；
  - 模型后端做成 **Pluggable Provider**（支持 Gemini Live / OpenAI / Anthropic / 本地 OpenAI-compatible）。

### 路线二：双脑全双工进阶路线 ——「DuplexOmni 快慢双系统」（V1.0 旗舰架构）
> 目标：解决复杂长程任务中「聊得快但干活笨」或「干活准但说话卡」的矛盾。

- **System 1（实时交互与微动作快脑，200~500ms 级）**：
  - 持续监听麦克风、观察屏幕动态帧、处理用户打断、驱动屏幕标注、执行简单确定性微动作（点击/滚动/快捷键/跟随指示）。
- **System 2（异步规划与复杂操作深脑，按需唤醒）**：
  - 接收任务目标，调用强推理 CUA（如 `GPT-6.1 Terra` / `Claude` / `OpenCUA-32B`）生成子步骤计划或批量动作宏（Action Macro），异步喂给 System 1 高速回放与校验。
- **速度秘密（Action Bursting）**：当 System 2 确定接下来 3~5 步无需等网络加载（如填表、多步菜单、画图形）时，直接下发带局部视觉断言的微动作序列，轻松冲上 **150~300 动作/分钟**。

### 路线三：100% 本地隐私优先路线 ——「端侧全开源栈」
> 目标：零云端依赖、零隐私泄露、面向 Apple Silicon / 本地 GPU 开发者。

- **实时交互脑**：**MiniCPM-o 4.5**（`llama.cpp-omni` / MLX）或自托管 **Qwen3-Omni**（`vLLM-Omni`）；
- **视觉定位器**：本地 **Qwen3-VL-8B**（或量化版 **UI-TARS-1.5 / 2**）+ 本机 AX 控件树；
- **杀手级卖点**：完全绕开 OpenAI 的 **$500/月 Pro 500 门槛**、**2.7 小时/周配额上限** 以及 **欧盟/英国/瑞士地区封锁**。

---

## 5. `open-skydive` 的差异化竞争定位

相比闭源且刚起步的 OpenAI Skydive，`open-skydive` 天然具备 5 个极具吸引力的开源卖点：
1. **跨平台**：原生支持 macOS + Windows + Linux（OpenAI 首发仅 macOS）；
2. **BYOK & 本地化**：自带 API Key 或完全本地运行，打破 $500/月与每周 2.7 小时限制；
3. **混合感知与执行**：Vision + Accessibility Tree + CDP + MCP，比纯像素点击更稳、更省 Token；
4. **可编程安全策略**：透明开源的本地安全规则引擎（自定义敏感 App 黑名单如银行/密码管理器、一键确认弹窗、完整本地审计日志）；
5. **插件化 Overlay & Skill 生态**：支持社区自定义 HUD、应用专属快捷键/MCP 技能包。

---

## 6. 建议的工程技术栈选型（待确认）

| 层级 | 选项 A：macOS 原生极致体验（对标 Skydive 体验） | 选项 B：跨平台优先（macOS + Windows + Linux） |
|---|---|---|
| **桌面壳与覆盖层** | Swift + SwiftUI + AppKit (`NSWindow` + `ScreenCaptureKit` + `CGEvent`) | **Rust + Tauri v2**（原生系统 API 绑定 + WebView 透明 Overlay / HUD） |
| **Agent 编排内核** | Python Sidecar（Pipecat / LiveKit Agents / 自研异步状态机）或纯 Swift/Rust | **TypeScript / Python** 可插拔 Agent Core，通过本地 WebSocket/gRPC/Unix Socket 通信 |
| **首期默认后端** | Gemini Live API + 本地 AX/视觉定位（同时支持 OpenAI Realtime + Terra） | 同左，内置 Provider 适配层 + 本地 Ollama/MLX/vLLM-Omni 接入 |
