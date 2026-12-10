<!-- doc/reaticle_docs/feats/player-fault-diagnostics-and-rolling-cache-solution.md -->

# 播放器故障智能诊断、可调抗抖动缓冲与动态滚动缓存升级方案

> **文档状态**：系统分析与架构设计（`/analyzer` 产出）  
> **目标范围**：WVP-GB28181-PRO 前端播放引擎（`web/`） + 后端信令/缓存调度层（`src/main/java/com/genersoft/iot/vmp/`） + ZLMediaKit 媒体面协同  
> **已锁定架构决策**：
> 1. **30~60 秒动态滚动缓存架构**：采用**混合双层架构**（服务端对“曾播放/重点通道”按需保活与短切片轮转 + 现有云端录像兜底，叠加前端 IndexedDB 本地环形缓存）。
> 2. **断流/失败 Fallback 交互策略**：采用**分级智能降级**（实时流失败时立即弹出结构化故障诊断卡片，提供“播放上次缓存（30-60s）”一键按钮，同时支持“自动静默回退缓存”偏好开关）。

---

## 1 Goal Description

### 1.1 现状痛点与问题定义

结合对当前代码库的事实盘点，WVP-PRO 播放链路存在三类核心体验与可靠性瓶颈：

1. **播放失败“黑盒化”，无根因诊断与可操作引导**：
   - 前端三大播放器（[jessibuca.vue](file:///d:/offices/Github/wvp-GB28181-pro/web/src/views/common/jessibuca.vue)、[rtcPlayer.vue](file:///d:/offices/Github/wvp-GB28181-pro/web/src/views/common/rtcPlayer.vue)、[h265web.vue](file:///d:/offices/Github/wvp-GB28181-pro/web/src/views/common/h265web.vue)）仅将 `error`、`timeout`、`loadingTimeout`、`WEBRTC_ICE_CANDIDATE_ERROR` 等底层异常输出至浏览器 `console.log`，未向上抛出至 [playerTabs.vue](file:///d:/offices/Github/wvp-GB28181-pro/web/src/views/common/playerTabs.vue) 或业务页面；
   - `rtcPlayer.vue` 在遇到 `-400 流不存在` 时存在 `100ms` 无限重试死循环，无退避也无失败提示；
   - [live/index.vue](file:///d:/offices/Github/wvp-GB28181-pro/web/src/views/live/index.vue) 仅以纯文本展示 `无信号` 或 `播放失败: [object]`，用户无法区分是 **H.265 浏览器硬解不支持**、**现场设备断电/断网**、**国标信令超时** 还是 **媒体服务异常**。
2. **实时播放零缓冲抗抖动能力不足**：
   - [jessibuca.vue](file:///d:/offices/Github/wvp-GB28181-pro/web/src/views/common/jessibuca.vue#L89) 硬编码 `videoBuffer: 0`，在 4G/5G 弱网、跨公网 NAT 或丢包抖动场景下极易出现花屏、频繁断流重连与卡顿，且缺乏面向用户的 1~5 秒平滑缓冲调节入口。
3. **无动态滚动缓存与兜底画面机制**：
   - 当现场摄像头意外断电、网络闪断或国标拉流失败时，窗口直接黑屏；即便设备在几秒前仍在正常推流，用户也无法回看断电前最后 30~60 秒的现场画面，无法满足安防值守“每次打开都能看到有效画面（或最近缓存）”的业务诉求。

### 1.2 核心改造目标

1. **全链路结构化故障诊断与 UI 覆层引导**：建立前后端统一的故障码分类体系，在播放器容器内渲染高可读性（字号严格 $\ge 12\text{px}$）的故障诊断卡片，精准指示故障原因（如 H.265 硬解不支持提示升级/切软解、现场断网/断电提示等）并提供一键自愈/切流/看缓存动作。
2. **实时播放 1~5 秒可调缓冲延迟技术**：支持全局与单窗口动态调节 `1s ~ 5s`（并保留 `0s` 极速模式）缓冲时长，按播放器协议物理边界差异化生效，在延迟与流畅度之间提供确定性可控平衡。
3. **混合双层 30~60 秒动态滚动缓存与四级 Fallback 机制**：构建“前端 IndexedDB 本地环形缓存（L1）+ 服务端热流短切片环形缓存（L2a）+ 现有云端录像尾部截断兜底（L2b）+ 末帧快照（L3）”四级回退链，并配合自动/手动降级开关与后台静默重连恢复机制。

---

## 2 Constraints & Boundary Contract Matrix

### 2.1 协议、浏览器与运行时硬边界契约

| 交互层级 | 约束对象 | 硬性约束规范与物理边界 (RFC / W3C / ZLM) | 架构防御与降级策略 |
| :--- | :--- | :--- | :--- |
| **L0 浏览器解码能力** | H.265 (HEVC) 硬件解码与安全上下文 | 1. Chrome/Edge 仅在支持 HEVC 硬解的 OS/GPU 且满足解码器配置（`hvc1.1.6.L93.B0`）时支持 MSE/WebCodecs 硬解；<br>2. `WebCodecs` (`VideoDecoder`) 强依赖安全上下文（HTTPS / localhost）；<br>3. 现状 [jessibuca.vue](file:///d:/offices/Github/wvp-GB28181-pro/web/src/views/common/jessibuca.vue#L91-L92) 硬编码 `useMSE: false, useWCS: false`（默认强制 WASM 软解），且开源版 WASM 对 4K/高码率 H.265 存在 CPU 瓶颈，易触发 `wasmDecodeError`。 | 1. 将 `useMSE`/`useWCS` 纳入 `playerSettings`（默认按探针能力启用硬解优先，或显式提供硬解/软解模式切换）；<br>2. 播放前调用能力探针（`MediaSource.isTypeSupported` + `VideoDecoder.isConfigSupported`）并结合后端 `StreamContent.mediaInfo.videoCodec` 预判；<br>3. 硬解不支持时弹出明确提示，提供一键切换 `H265web` 或 `Jessibuca WASM`；**L2 缓存回放若为 H.265 且浏览器无硬解能力，禁止直接用原生 `<video>` 播 MP4，必须复用 ZLM `loadMP4File` + `PlayerTabs` 软解回放**。 |
| **L1 播放协议与缓冲边界** | WS-FLV vs WebRTC 延迟控制 | 1. **WS-FLV（Jessibuca / H265web）**：基于 TCP/WebSocket，支持客户端积攒 `1~5s` 帧缓冲吸收网络抖动；<br>2. **WebRTC（ZLMRTCClient）**：基于 UDP/RTP/SRTP，协议设计面向 $< 500\text{ms}$ 超低延迟，浏览器不原生支持 5 秒级播放缓冲（`playoutDelayHint` 仅部分 Chromium 支持且上限受限）。 | 1. `1~5s` 可调缓冲以 **Jessibuca (WS-FLV)** 为主力承载；<br>2. 当用户处于 WebRTC 模式且将缓冲调至 $> 1\text{s}$ 时，UI 明确提示“WebRTC 为超低延迟协议不支持长缓冲”，提供一键切换至 `Jessibuca (WS-FLV)` 生效。 |
| **L2 浏览器存储、分片头与 WebGL 边界** | IndexedDB 配额、MediaRecorder 初始化头与 WebGL 截图 | 1. 单路 4Mbps 视频 60 秒约占 $30\text{MB}$；多路 9 分屏并发缓存若不设上限会导致 OOM 或 `QuotaExceededError`；多标签页并发写入存在事务与 LRU 竞争；<br>2. `MediaRecorder.start(5000)` 仅第 0 片含 Init Segment，FIFO 淘汰第 0 片后后续分片无法独立 `<video>` 播放；<br>3. Jessibuca/H265web 使用 WebGL 渲染（`preserveDrawingBuffer` 默认关闭），异步 `canvas.toDataURL()` 会抓出全黑图。 | 1. **存储配额与多标签页协调**：每片 `5s` 环形 FIFO（`6~12` 片 = `30~60s`），单通道上限 `30MB`、全局 `200MB`（LRU），写入前检测 `navigator.storage.estimate()`，并通过 `BroadcastChannel` + 按通道锁防多标签页 LRU 冲突；<br>2. **分片独立可播**：L1 采集采用“保留 Init Segment + MSE `SourceBuffer` 顺序喂入”或“5s 独立分片 + 双 `<video>` 预加载无缝切换”；<br>3. **L3 末帧抓拍**：强制调用播放器内置同步截图接口（`jessibuca.screenshot()` / `h265web.snapshot(canvas)`），禁止异步直接读 WebGL Canvas。 |
| **L3 服务端带宽、录制互斥与跨节点存储** | ZLM 拉流保活、单流单录制器互斥与远程清理 | 1. 全量常驻拉流/录制会打爆带宽与磁盘（参考 [2026-10-14-wvp-aio-freeze-and-recording-exhaustion-analysis.md](file:///d:/offices/Github/wvp-GB28181-pro/doc/reaticle_docs/debug/2026-10-14-wvp-aio-freeze-and-recording-exhaustion-analysis.md)）；<br>2. ZLM 同流仅支持单一 MP4 录制器（`type=1`），与现有 `RecordPlan` 互斥；<br>3. `ZLMHttpHookListener.on_record_mp4` 默认触发 `CloudRecordServiceImpl` 无条件写入 `wvp_cloud_record` 表；<br>4. WVP 与 ZLM 可能异机/容器分离部署，且 `<video>` 无法自动携带 `access-token` 请求头。 | 1. **按需池与互斥**：仅对“近期活跃通道（TTL 默认 10 分钟）”或“重点保障白名单”保活（上限 `maxActiveStreams=16`）；启动短切片前先检查 `recordPlanService.recording(app, stream)`，**若已在正式录制则直接复用其切片，严禁重复 `startRecord` 或 `stopRecord`**；<br>2. **记录隔离**：`on_record_mp4` 按 `customized_path` / 路径前缀分流，滚动缓存切片不落库 `wvp_cloud_record`；<br>3. **HTTP 可达与远程清理**：缓存目录置于 ZLM `http.rootPath` 子路径下（可单独挂载 `tmpfs`），过期清理优先通过 ZLM REST API（`deleteRecordDirectory`）或 `AssistRESTfulUtils` 执行；播放 URL 附带短期签名 Token 并配置 ZLM CORS。 |
| **L4 国标信令与设备状态** | GB28181 设备离线/断电精准判别 | 1. 设备突然断电不会发送 SIP `BYE` 或注销报文，需等待心跳超时（默认 60s）平台才会将设备标为离线；<br>2. 断电窗口期内发起点播会表现为 `InviteErrorCode` `-1`（信令超时）或 `-2`（收流超时）。 | 后端（含 `PlayController` 与 `ChannelController.play` 补齐 `DeferredResult.onTimeout`）在点播失败响应中显式透传结构化诊断载荷，前端综合信令超时 + 心跳滞后时间准确判定“现场硬件网络断开或断电”。 |
| **L5 UI 可读性底线** | 生理可读字阶约束 | 播放器叠层诊断卡片、缓存状态横幅、延迟调节器在 1/4/6/9 分屏下均不可缩小至不可读状态。 | 所有文字严格满足 $\text{font-size} \ge 12\text{px}$（`0.75rem`），禁止使用 `transform: scale(<1)` 压缩文字；多宫格小窗口采用精简摘要布局 + Tooltip 展开完整诊断建议。 |
| **L6 直播与回放模式隔离** | `PlayerTabs` 复用边界 | `PlayerTabs` 同时被 [cloudRecord/player.vue](file:///d:/offices/Github/wvp-GB28181-pro/web/src/views/cloudRecord/player.vue) 等录像回放页复用，回放历史录像不应写入 L1 滚动缓存或叠加 1~5s 直播缓冲。 | 为 `PlayerTabs` 增加 `mode="live" \| "playback"`（默认 `"live"`）及 `enableRollingCache` prop；仅 `live` 模式激活抗抖动长缓冲与 L1 环形录制。 |

---

## 3 Fact Grounding & Prerequisites (事实锚定与前置验证)

在 `/builder` 进入编码落地前，必须通过 `/collector` 与 `/researcher` 闭环核验以下事实缺口，严禁凭假设编写胶水代码：

### 3.1 `[Requires /collector]` 本地工作区事实基准核验清单

| 编号 | 待核验目标路径 / 模块 | 需提取的确切事实与接口契约 |
| :--- | :--- | :--- |
| **C1** | `web/public/static/js/jessibuca/jessibuca.js` | 核实当前打包的 Jessibuca 确切版本号，确认是否支持运行期动态 `setBufferTime(sec)` 或必须重建实例生效 `videoBuffer`，确认开源版直播模式是否支持 `1.05x~1.15x` 小数追帧倍速及 `stats` 事件结构。 |
| **C2** | `web/public/static/js/h265web/h265webjs-v20221106.js` & `index.d.ts` | 核实 `h265web` 暴露的错误回调钩子（如 `onError` / `onLoadError`）与 `extInfo` 缓冲时长参数，确认能否拦截网络断开与解码失败。 |
| **C3** | `ChannelController.java` (`/api/common/channel/play`)、`PlayController.java` (`/api/play/start/{deviceId}/{channelId}`) & `PlayServiceImpl.java` | 核实 `ChannelController.play` 缺少 `DeferredResult.onTimeout(...)` 的补齐方式，以及 `InviteErrorCode` 与设备离线状态在 `WVPResult` 中的透传路径。 |
| **C4** | `ZLMHttpHookListener.java` (`onStreamNoneReader`, `onRecordMp4`)、`MediaServiceImpl.java`、`CloudRecordServiceImpl.java` & `ZLMRESTfulUtils.java` | 核实 `MediaServiceImpl.closeStreamOnNoneReader` 与 `recordPlanService.recording` 的协同逻辑、`CloudRecordServiceImpl.onApplicationEvent(MediaRecordMp4Event)` 落库拦截点、以及 `ZLMRESTfulUtils` 是否已封装 `startRecord`/`stopRecord`/`deleteRecordDirectory`。 |
| **C5** | `web/src/utils/request.js` & `web/src/views/live/index.vue` | 核实 `request.js` 当前对非 `0` 码 `throw res.msg`、未判空 `error.response` 及注释 `Promise.reject(error)` 的影响范围，确保仅对请求级 opt-in (`returnFullError: true`) 的播放接口透传完整 `res`。 |

### 3.2 `[Requires /researcher]` 外部公网与第三方规范核验清单

| 编号 | 查证主题与关键词 | 需验证的权威事实 |
| :--- | :--- | :--- |
| **R1** | ZLMediaKit REST API `startRecord` / `customized_path` / `max_second` | 查证目标 ZLM 版本对 `startRecord(type=1, max_second=15, customized_path=...)` 动态指定短切片与隔离目录的支持情况，以及 `on_record_mp4` 回调是否携带 `customized_path` 以区分“滚动缓存切片”与“正式云端录像”。 |
| **R2** | 浏览器 HEVC 硬解探测 (`MediaSource.isTypeSupported` / `WebCodecs VideoDecoder.isConfigSupported`) | 查证 Chrome/Edge/Safari/Firefox 对 `hvc1` / `hev1` 的准确 codec string 探测方案，避免误报“不支持 H.265”。 |
| **R3** | 前端视频环形切片采集方案对比（`MediaRecorder` on Canvas vs WS-FLV 旁路 GOP 切片） | 验证在 Jessibuca Canvas 渲染场景下，`canvas.captureStream()` + `MediaRecorder` 录制 `video/webm;codecs=vp8/h264`（每 5s 一个 Blob）的 CPU 开销与兼容性，对比直接监听 WS-FLV 二进制流重组的可行性。 |

### 3.3 Unverified Assumptions (未验证假设清零防御)

- **假设 A1（待 C1 核实）**：假定本地 `jessibuca.js` 支持动态调整 `videoBuffer`（若不支持动态修改，则调整滑块时通过平滑重建实例 + 保持最后一帧底图过渡实现无黑屏切换）；同时待核实开源版在直播模式下是否支持 `1.05x~1.15x` 小数倍速追帧，若不支持则退化为“超水位跳至最新关键帧/重置缓冲”。
- **假设 A2（待 R1 核实）**：假定当前部署的 ZLMediaKit 支持 `startRecord` 的 `max_second`（10~15s 短切片）与 `customized_path`；若旧版 ZLM 不支持 `customized_path`，则需通过独立 `vhost` 或前缀命名规则在 `on_record_mp4` 中分流，避免污染正式云端录像表 `wvp_cloud_record`。
- **假设 A3（待 R3 核实）**：假定前端 L1 滚动缓存优先采用“低开销旁路分片”（对 `Jessibuca` / `H265web` 的 Canvas 采用 `captureStream` + `MediaRecorder` 5s 分片，或对 `<video>` 元素直接 `captureStream`）；若在无 GPU 加速的低配终端上 `MediaRecorder` 编码占用过高，则降级为仅在单画面/焦点窗口启用 L1 录制，其余宫格依赖 L2 服务端缓存。
- **假设 A4（部署与配置边界，需架构确认）**：假定 WVP 与 ZLM 可能分离部署，滚动缓存清理优先走 ZLM REST API (`deleteRecordDirectory`) 而非假定本地磁盘同机挂载；“重点保障常驻缓存”通道首期采用 `user-settings.rolling-cache.pinned-channels` 静态配置白名单，避免引入数据库表结构迁移（若需界面勾选落库，可作为后续增量迭代）。

---

## 4 Architecture & System Decomposition

### 4.1 整体分层架构与数据流拓扑

```mermaid
graph TD
    subgraph Frontend_UI [前端交互与诊断层 web/src]
        LiveView[live/index.vue 槽位状态机] --> PlayerSlot[PlayerSlot 容器: 即使 streamInfo=null 也挂载]
        DialogView[devicePlayer.vue / channel/player.vue] --> PlayerSlot
        PlayerSlot --> PlayerTabs[playerTabs.vue mode=live/playback]
        PlayerSlot --> FaultOverlay[PlayerFaultOverlay.vue 故障诊断卡片]
        PlayerSlot --> FallbackPlayer[CacheFallbackPlayer.vue 双模缓存回放]
        PlayerTabs --> BufferCtrl[缓冲延迟调节器 0s / 1~5s]
        FallbackPlayer --> CacheBanner[离线缓存回放横幅 + 静默重连状态]
    end

    subgraph Frontend_Engine [前端播放引擎与 L1 缓存层]
        PlayerTabs --> Jessibuca[jessibuca.vue WS-FLV]
        PlayerTabs --> RtcPlayer[rtcPlayer.vue WebRTC]
        PlayerTabs --> H265Web[h265web.vue WASM]
        
        Jessibuca -->|标准化错误/状态事件| DiagEngine[FaultDiagnosticEngine 故障判决引擎]
        RtcPlayer -->|标准化错误/状态事件| DiagEngine
        H265Web -->|标准化错误/状态事件| DiagEngine
        CodecProbe[BrowserCodecProbe H.265硬解探针] --> DiagEngine
        
        Jessibuca -.->|live模式旁路 5s 切片 + 同步截图| L1Ring[RollingCacheManager L1 环形缓存]
        RtcPlayer -.->|live模式旁路 5s 切片| L1Ring
        L1Ring -->|FIFO 30~60s + 末帧快照| IDB[(IndexedDB wvp_rolling_cache)]
        FallbackPlayer -->|H.264/WebM 直播| Html5Video[HTML5 Video MSE/双标签]
        FallbackPlayer -->|H.265 无硬解走软解| ZlmLoadMp4[ZLM loadMP4File -> PlayerTabs]
    end

    subgraph Backend_WVP [后端信令与 L2 缓存调度层 WVP-PRO]
        PlayAPI[PlayController / ChannelController] -->|结构化错误码 + 超时兜底 + 心跳状态| DiagEngine
        CacheAPI[RollingCacheController /api/rolling-cache/latest] --> CacheMgr[RollingCacheService L2 调度器]
        
        ZLMHook[ZLMHttpHookListener] -->|on_stream_none_reader| MediaSvc[MediaServiceImpl]
        MediaSvc -->|检查 RecordPlan 互斥| HotPool[HotStreamKeepalivePool 热流保活池 LRU]
        ZLMHook -->|on_record_mp4 分流: 缓存切片不落库| CacheMgr
        ZLMHook -->|正式录像事件| CloudRec[CloudRecordService 现有云端录像]
        
        CacheMgr -->|L2a 热流短切片 30~60s| RollingDir[(ZLM http.rootPath/rolling_cache)]
        CacheMgr -->|L2b 无热流/正式录制时兜底查询| CloudRec
    end

    subgraph Media_Plane [媒体面 ZLMediaKit]
        ZLM[ZLMediaKit Server] -->|WS-FLV / WebRTC 实时流| Frontend_Engine
        ZLM -->|10~15s 短切片 MP4| RollingDir
        ZLM -->|MP4 签名直链 OR loadMP4File 软解流| FallbackPlayer
    end
```

### 4.2 核心模块分解与契约设计

#### 模块一：全链路故障诊断分类引擎（`FaultDiagnosticEngine` + 后端结构化错误透传）

1. **统一故障分类字典（`FaultCategory`）**：

| 故障分类码 (`faultCode`) | 触发判定条件（前端 + 后端联合） | UI 弹窗核心文案与用户引导 | 推荐自愈/快捷操作按钮 |
| :--- | :--- | :--- | :--- |
| `CODEC_H265_UNSUPPORTED` | 后端 `mediaInfo.videoCodec == H265/HEVC`，且前端探针或 Jessibuca 抛出 `webcodecsH265NotSupport` / `mediaSourceH265NotSupport` | **H.265 硬件解码不支持**：当前视频流为 H.265 编码，您的浏览器或显卡硬件不支持硬解，建议升级浏览器/显卡驱动或切换软件解码。 | `[一键切换 H265web 软解]` / `[启用 WASM 软解]` |
| `DECODE_WASM_ERROR` | Jessibuca 抛出 `wasmDecodeError` 或连续丢帧/花屏超阈值 | **视频解码异常**：高码率或异常帧导致软件解码失败，可尝试增大缓冲或切换播放器。 | `[增大缓冲至 3s 重试]` / `[切换播放器]` |
| `DEVICE_OFFLINE_OR_POWER_OFF` | 后端返回设备离线、`InviteErrorCode` 为 `-1`（信令超时）/`-2`（收流超时）/`-14`（TCP 拒连），或心跳已滞后 | **现场设备网络断开或已断电**：设备未响应拉流指令（最后在线时间：`HH:mm:ss`），请检查现场供电与网线连接。 | `[播放上次缓存 (最近 XX 秒)]` *(若有)* / `[重试连接]` |
| `STREAM_INTERRUPTED` | 直播中途触发 `heartTimeout` / `delayTimeout` / `websocketError` 且重连 3 次失败 | **实时视频流中断**：现场网络剧烈波动或设备掉线，当前无法继续接收实时画面。 | `[播放上次缓存 (最近 XX 秒)]` / `[调大缓冲至 3s 重连]` |
| `WEBRTC_NEGOTIATION_FAILED` | `ZLMRTCClient` 触发 ICE 失败或 Offer/Answer 交换失败（消除原 100ms 死循环，改为最多 3 次指数退避） | **WebRTC 建链失败**：UDP 端口受限或 NAT 穿透失败，建议切换至兼容性更好的 WS-FLV 模式。 | `[一键切换 Jessibuca (WS-FLV)]` |
| `BROWSER_AUTOPLAY_BLOCKED` | 浏览器策略拦截带音频自动播放（`NotAllowedError`） | **浏览器拦截了自动播放**：请点击下方按钮以静音方式开始播放。 | `[静音立即播放]` |
| `SERVER_OR_RESOURCE_ERROR` | 后端返回 `-3`（资源耗尽）、`-8`（SSRC 不可用）、HTTP 5xx | **流媒体服务繁忙或异常**：后端信令/媒体节点资源不足，请联系管理员检查 ZLM 节点状态。 | `[查看上次缓存]` / `[重试]` |

2. **后端错误载荷增强与前端拦截器兼容**：
   - 保持 `WVPResult<T>` 现有 `code`、`msg`、`data` 结构不变，新增 `@JsonInclude(Include.NON_NULL)` 可选字段 `faultInfo`（包含 `faultCode`、`inviteErrorCode`、`deviceOnline`、`lastKeepaliveTime`、`hasRollingCache`、`rollingCacheDurationSec`）。
   - 为 [ChannelController.java](file:///d:/offices/Github/wvp-GB28181-pro/src/main/java/com/genersoft/iot/vmp/gb28181/controller/ChannelController.java#L312)（`/api/common/channel/play`）补齐 `DeferredResult.onTimeout(...)`，超时时返回结构化 `faultInfo` 而非 HTTP 503。
   - **拦截器向后兼容**：[request.js](file:///d:/offices/Github/wvp-GB28181-pro/web/src/utils/request.js) 默认保持 `throw res.msg` 不破坏全站历史页面；仅为点播请求增加请求级配置 `returnFullError: true`（`catch(err)` 接收完整 `res` 对象含 `faultInfo`），同时修复 `error.response` 未判空与注释掉 `Promise.reject(error)` 的既有隐患。
3. **槽位级挂载与播放器既有缺陷修复**：
   - 改造 [live/index.vue](file:///d:/offices/Github/wvp-GB28181-pro/web/src/views/live/index.vue#L44-L50) 渲染逻辑：将“无信号/正在拉流/诊断卡片/缓存回放”提升至分屏槽位容器层，确保 API 首帧即失败（`streamInfo === null`）时 `PlayerFaultOverlay` 与 `CacheFallbackPlayer` 仍可正常挂载。
   - 修正 [jessibuca.vue](file:///d:/offices/Github/wvp-GB28181-pro/web/src/views/common/jessibuca.vue#L198-L200) `playBtnClick` 误用 `this.videoUrl` 的缺陷（应优先 `this.localVideoUrl || this.videoUrl`），并将 `useMSE` / `useWCS` 纳入 `playerSettings`（不再硬编码 `false`），使 H.265 硬解探测与降级链路真实闭环。

#### 模块二：实时播放 1~5 秒可调抗抖动缓冲引擎

1. **缓冲配置状态与持久化**：
   - 在 Vuex 新增 `playerSettings` 模块（同步至 `localStorage['wvp_player_settings']`）：
     ```json
     {
       "bufferSeconds": 2.0,
       "enableAutoFallback": false,
       "rollingCacheSeconds": 60,
       "enableL1LocalCache": true
     }
     ```
   - 档位设计：`极速 (0s)` | `低延迟 (1s)` | `均衡 (2s，默认)` | `抗抖动 (3s)` | `强抗抖动 (5s)`，同时支持滑块在 `1.0s ~ 5.0s` 间按 `0.5s` 步进微调。
2. **数学模型与延迟-流畅度权衡**：
   - 端到端显示延迟：
     $$T_{\text{e2e}} = T_{\text{encode}} + T_{\text{net\_rtt}}/2 + T_{\text{zlm\_gop}} + B_{\text{player}}$$
   - 其中 $B_{\text{player}} \in [1.0, 5.0]\text{s}$ 为播放器抗抖动水池深度。当网络突发抖动持续时间 $\Delta t_{\text{jitter}} < B_{\text{player}}$ 时，播放器消费水池存量帧而不发生卡顿；同时设置水位上限 $B_{\text{max}} = B_{\text{player}} + 1.5\text{s}$，超过上限时优先通过微调倍速（`1.05x`~`1.15x`）追帧，若开源版 Jessibuca 直播模式不支持小数倍速，则退化为“跳至最新关键帧 / 重置缓冲水位”，避免延迟无限累积。
3. **跨播放器协议与模式隔离适配**：
   - **模式隔离**：仅当 `PlayerTabs` 的 `mode === 'live'` 时启用 `1~5s` 抗抖动缓冲；[cloudRecord/player.vue](file:///d:/offices/Github/wvp-GB28181-pro/web/src/views/cloudRecord/player.vue) 等录像回放页面传 `mode="playback"`，保持零干预。
   - **Jessibuca**：将 `videoBuffer` 从硬编码 `0` 改为 `this.bufferSeconds`，并在 `playerTabs.vue` 工具栏提供实时缓冲调节控件。
   - **H265web**：根据 `/collector` 核验结果映射至其内部缓冲长度参数。
   - **WebRTC**：当 `bufferSeconds > 1.0` 时，在调节控件旁展示轻提示徽标（“WebRTC 不支持长缓冲，点击切至 WS-FLV”），不强行破坏 WebRTC 信令。

#### 模块三：混合双层 30~60 秒动态滚动缓存与四级 Fallback 状态机

1. **四级回退决策时序**：

```mermaid
stateDiagram-v2
    [*] --> Connecting: 打开通道 / 发起点播
    Connecting --> LivePlaying: 实时流首帧渲染成功
    Connecting --> FaultDiagnosing: 信令失败 / 超时 / 解码失败

    LivePlaying --> LivePlaying: 正常播放 + L1 每 5s 写入环形切片
    LivePlaying --> Reconnecting: 心跳超时 / 断流
    Reconnecting --> LivePlaying: 指数退避重连成功
    Reconnecting --> FaultDiagnosing: 重连 3 次仍失败

    FaultDiagnosing --> CheckCache: 弹出结构化故障诊断卡片
    CheckCache --> CacheReady: 命中 L1 本地缓存 OR L2 服务端缓存
    CheckCache --> NoCacheFallback: L1 & L2 均无缓存

    CacheReady --> PlayingCache: 用户点击"播放上次缓存" OR 已开启"自动静默回退"
    PlayingCache --> LiveRecoveryPrompt: 后台低频探测实时流已恢复
    LiveRecoveryPrompt --> Connecting: 用户点击"切回实时画面"

    NoCacheFallback --> Connecting: 用户点击重试 / 切换软解
```

2. **L1 前端本地环形缓存（`RollingCacheManager`）**：
   - **存储引擎与多标签页防冲突**：IndexedDB 数据库 `wvp_rolling_cache`，对象仓库 `chunks`（主键 `[channelKey, seq]`，索引 `channelKey`, `updatedAt`）与 `snapshots`（存最新关键帧 JPEG Blob）。通过 `BroadcastChannel('wvp_rolling_cache_lock')` 协调多标签页下的全局 200MB LRU 淘汰事务，避免并发读写冲突；仅在 `mode === 'live'` 下启用录制。
   - **切片粒度与 Init Segment 保障**：每 `5s` 产出一个可播放分片，每通道滚动窗口 `W = 60s`（保留最新 12 片，旧片立即删除）。严禁直接丢弃 `MediaRecorder` 的首片头信息：若采用单 `MediaRecorder` 连续分片，必须将第 0 片的初始化头（Init Segment）单独持久化并在回放时前置拼接至 MSE `SourceBuffer`；若采用独立 5s 分片，则通过双 `<video>` 预加载交替隐藏切换消除黑屏闪烁。
   - **L3 末帧抓拍**：由于 Jessibuca/H265web 的 WebGL 上下文默认关闭 `preserveDrawingBuffer`，严禁异步对 Canvas 调用 `toDataURL()`，必须通过播放器内置同步截图接口（`jessibuca.screenshot()` / `h265web.snapshot(canvas)`）按需采集快照。
   - **容量数学约束**：
     $$S_{\text{ch}} = \frac{R_{\text{kbps}} \times W_{\text{sec}}}{8 \times 1024} \text{ MB}$$
     以常见 1080P 码流 $R = 2048\text{ kbps}$、$W = 60\text{s}$ 计算，单路约 $15\text{ MB}$；4Mbps 约 $30\text{ MB}$。通过硬限制单通道 $\le 30\text{ MB}$、全局 IndexedDB $\le 200\text{ MB}$（跨通道 LRU 淘汰），确保多分屏下绝不撑爆浏览器内存与磁盘。
   - **双模回放组装**：
     - **H.264 / WebM（L1 本地缓存）**：按 `seq` 升序取出最近 `30~60s` 分片，在 `CacheFallbackPlayer.vue` 中通过 MSE `SourceBuffer` 或双 `<video>` 队列无缝循环播放，并标注原始录制起止时间戳；
     - **H.265 无硬解兼容路由（L2 服务端缓存）**：当 `videoCodec == H265/HEVC` 且 `BrowserCodecProbe` 判定浏览器不支持 `<video>` 硬解时，`CacheFallbackPlayer.vue` 自动经由 ZLM `loadMP4File` 接口转封装为 WS-FLV 流，交由 `PlayerTabs`（WASM / H265web）软解回放，避免原生 `<video>` 黑屏报错。

3. **L2 服务端热流滚动缓存 + 云端录像兜底（WVP + ZLM）**：
   - **新增聚合查询接口**：`GET /api/rolling-cache/latest`（入参 `channelId` 或 `app` + `stream`），返回：
     - `sourceType`：`HOT_ROLLING`（热流短切片） | `CLOUD_RECORD`（云端录像尾部） | `NONE`
     - `videoCodec`：标识编码类型（如 `H264` / `H265`），供前端决定直播 MP4 还是走 `loadMP4File` 软解；
     - `segments`：按时间升序排列的可播放 MP4 URL 列表（覆盖最后 30~60 秒，带短期签名 Token 解决 `<video>` 无法传 `access-token` 头问题）或 `cloudRecordId`（用于 H.265 走 `loadRecord`），含 `startTime`、`endTime`、`durationSec`、`seekOffsetSec`（若来自长云端录像文件，指示前端直接 `seek` 至 `duration - 60s` 起播）。
   - **L2a 热流按需保活池（`HotStreamKeepalivePool`）与录制互斥**：
     - 当通道被用户播放过，自动进入热流池（TTL 默认 `10 分钟`，可通过 `user-settings.rolling-cache.keepalive-ttl-seconds` 配置）；重点保障通道首期通过 `user-settings.rolling-cache.pinned-channels` 白名单配置。
     - **单流单录制器互斥**：`MediaServiceImpl.closeStreamOnNoneReader` 与 `HotStreamKeepalivePool` 在触发热流短切片前，必须先检查 `recordPlanService.recording(app, stream)`；**若该流已有正式云端录像计划在录制，禁止重复调用 `startRecord` 或在淘汰时调用 `stopRecord`**，L2 查询直接复用其最新正式录像切片。
     - **事件隔离与远程清理**：未在正式录制中的热流保活通道，触发 ZLM 录制 `15s` 短切片至 ZLM `http.rootPath` 下的独立子目录（如 `rolling_cache/`，可单独挂载 `tmpfs` 并配置 ZLM CORS）；`ZLMHttpHookListener.onRecordMp4` 根据 `customized_path` / 路径前缀分流，**拦截滚动缓存切片，禁止向 `CloudRecordServiceImpl` 写入 `wvp_cloud_record` 表**；过期切片由调度器优先通过 ZLM REST API（`deleteRecordDirectory`）或 `AssistRESTfulUtils` 清理，兼容 WVP 与 ZLM 异机/容器分离部署。 *(注：若媒体节点为 ABL 等非 ZLM 引擎，L2a 热流短切片优雅降级为跳过，回退至 L1 与 L2b)。*
     - 磁盘占用边界：
       $$D_{\text{total}} \le N_{\text{max}} \times \frac{R_{\text{max}} \times (W + T_{\text{seg}})}{8 \times 1024}$$
       当 $N_{\text{max}}=16, R_{\text{max}}=4096\text{ kbps}, W=60\text{s}, T_{\text{seg}}=15\text{s}$ 时，服务端峰值磁盘占用 $\le 16 \times 37.5\text{ MB} = 600\text{ MB}$，完全可控。
   - **L2b 现有云端录像自动兜底**：
     - 若通道不在热流池（如普通通道首次打开即已断电），`RollingCacheService` 自动查询 `CloudRecordService` 获取最新一条录像记录；若存在且录像结束时间在可接受窗口内（可配，默认不限或最近 7 天，UI 明确标注“历史录像时间”），返回播放地址（或 `cloudRecordId` 走 `loadMP4File`）与尾部 `60s` 偏移量，实现零额外带宽成本的兜底画面。

---

## 5 Work Breakdown Structure (WBS) & Execution Topology

### 5.1 推荐执行编排拓扑（Execution Topology Recommendation）

- **Phase 0（事实锚定门禁）**：推荐 `run_workflow` 或并行 `Subagent`（并行执行 `/collector` 核验本地 C1~C5 + `/researcher` 查证外部 R1~R3，耗时最短且输出结构化事实契约）。
- **Phase 1 ~ Phase 4（核心实现）**：由于前后端高度解耦（前端播放引擎/IndexedDB/诊断 UI vs 后端热流池/ZLM Hook/滚动缓存 API），推荐用户在确认本方案后显式触发 `/swarm` 并行推进前端与后端两个工作流（隔离 `workspace: "share"`），或按顺序在主会话 `Single` 逐步交付。*(注：遵循平台约束，不自动拉起 `/swarm`，需用户显式指令触发。)*

### 5.2 分阶段任务拆解与文件影响清单

| 阶段 | 任务项 | 核心交付内容 | 涉及文件清单（增量修改 / 新增） |
| :--- | :--- | :--- | :--- |
| **Phase 0** | 事实锚定核验 | 核实 Jessibuca/H265web 版本能力、ZLM `startRecord` 参数、`request.js` 错误拦截、`ChannelController.play` / `PlayServiceImpl` 错误透传与 `CloudRecordServiceImpl` 事件落库逻辑 | 只读核验，产出事实核验记录 |
| **Phase 1** | 后端结构化故障诊断与 L2 滚动缓存服务 | 1. `UserSetting` 新增 `rollingCache` 配置项，`WVPResult` 新增可选 `faultInfo`；<br>2. `ChannelController.play`（补齐 `onTimeout`）与 `PlayController` 失败响应附加结构化 `faultInfo`；<br>3. 实现 `HotStreamKeepalivePool`（LRU + `RecordPlan` 互斥）、`RollingCacheService`（热流短切片管理 + ZLM REST 远程清理 + `CloudRecordService` 尾部兜底）及 `RollingCacheController`；<br>4. `MediaServiceImpl` 与 `ZLMHttpHookListener` 集成 `onStreamNoneReader` 保活判决与 `onRecordMp4` 缓存切片分流，`CloudRecordServiceImpl` 跳过滚动缓存事件落库。 | `[MODIFY]` `src/main/java/com/genersoft/iot/vmp/conf/UserSetting.java`<br>`[MODIFY]` `src/main/java/com/genersoft/iot/vmp/vmanager/bean/WVPResult.java`<br>`[MODIFY]` `src/main/java/com/genersoft/iot/vmp/gb28181/controller/ChannelController.java`<br>`[MODIFY]` `src/main/java/com/genersoft/iot/vmp/gb28181/controller/PlayController.java`<br>`[MODIFY]` `src/main/java/com/genersoft/iot/vmp/service/impl/MediaServiceImpl.java`<br>`[MODIFY]` `src/main/java/com/genersoft/iot/vmp/service/impl/CloudRecordServiceImpl.java`<br>`[MODIFY]` `src/main/java/com/genersoft/iot/vmp/media/zlm/ZLMHttpHookListener.java`<br>`[MODIFY]` `src/main/java/com/genersoft/iot/vmp/media/zlm/ZLMRESTfulUtils.java`<br>`[NEW]` `src/main/java/com/genersoft/iot/vmp/media/cache/RollingCacheService.java`<br>`[NEW]` `src/main/java/com/genersoft/iot/vmp/media/cache/HotStreamKeepalivePool.java`<br>`[NEW]` `src/main/java/com/genersoft/iot/vmp/vmanager/cache/RollingCacheController.java` |
| **Phase 2** | 前端故障诊断引擎与 1~5s 缓冲控制 | 1. 改造 `request.js`（支持 `returnFullError` opt-in、修复空指针与 `Promise.reject`）并注册 Vuex `playerSettings` 模块；<br>2. 新增 `codecProbe.js`（H.265 硬解探测）与 `faultDiagnostic.js`（统一故障分类器）；<br>3. 改造 `jessibuca.vue`（开放 `useMSE`/`useWCS` 与 `bufferSeconds`、修复 `playBtnClick`）、`rtcPlayer.vue`（消除 100ms 死循环）、`h265web.vue`：全量向父组件 emit 标准化 `play-error` / `stream-interrupted` 事件；<br>4. 改造 `playerTabs.vue`：增加 `mode="live" \| "playback"` 隔离、集成缓冲调节器（0s / 1~5s）、协议不兼容提示、自动/手动 Fallback 开关；<br>5. 新增 `PlayerFaultOverlay.vue` 诊断卡片（字号严格 $\ge 12\text{px}$）。 | `[MODIFY]` `web/src/utils/request.js`<br>`[MODIFY]` `web/src/store/index.js`<br>`[NEW]` `web/src/utils/player/codecProbe.js`<br>`[NEW]` `web/src/utils/player/faultDiagnostic.js`<br>`[NEW]` `web/src/store/modules/playerSettings.js`<br>`[NEW]` `web/src/views/common/PlayerFaultOverlay.vue`<br>`[MODIFY]` `web/src/views/common/jessibuca.vue`<br>`[MODIFY]` `web/src/views/common/rtcPlayer.vue`<br>`[MODIFY]` `web/src/views/common/h265web.vue`<br>`[MODIFY]` `web/src/views/common/playerTabs.vue` |
| **Phase 3** | 前端 L1 环形缓存与四级 Fallback 联动 | 1. 新增 `rollingCacheDb.js`（IndexedDB 封装 + 容量/LRU 闸门 + `BroadcastChannel` 多标签锁）与 `rollingCacheRecorder.js`（Init Segment 保护 + 5s 分片 + 同步截图 API 抓拍）；<br>2. 新增 `CacheFallbackPlayer.vue`（H.264/WebM 直播 + H.265 经 ZLM `loadMP4File` 软解双路由 + 顶部离线缓存横幅 + 后台低频重连探针）；<br>3. 改造 `live/index.vue`（槽位状态机使 `streamInfo=null` 亦可挂载诊断/缓存）、`devicePlayer.vue`、`channel/player.vue`；确认 `cloudRecord/player.vue` 传 `mode="playback"` 隔离，其余入口（`jtDevicePlayer.vue`、`streamProxy/player.vue`、`streamPush/player.vue`）按需复用 `PlayerSlot` 壳组件。 | `[NEW]` `web/src/utils/player/rollingCacheDb.js`<br>`[NEW]` `web/src/utils/player/rollingCacheRecorder.js`<br>`[NEW]` `web/src/api/rollingCache.js`<br>`[NEW]` `web/src/views/common/CacheFallbackPlayer.vue`<br>`[MODIFY]` `web/src/views/live/index.vue`<br>`[MODIFY]` `web/src/views/device/dialog/devicePlayer.vue`<br>`[MODIFY]` `web/src/views/channel/player.vue`<br>`[MODIFY]` `web/src/views/cloudRecord/player.vue` |
| **Phase 4** | 集成验证、压测与防回归检查 | 弱网抖动模拟、H.265 降级测试、拔网线/断电 30~60s 缓存回放验证、9 分屏内存/磁盘上限压测 | 单元测试 + 手工验收用例（见第 6 节） |

---

## 6 Verification Plan

### 6.1 硬性验收标准（Acceptance Criteria）

1. **故障诊断准确率**：模拟以下 5 类故障时，播放器覆层 100% 弹出对应中文诊断卡片与快捷操作，无控制台静默吞错、无无限转圈：
   - H.265 流在不支持硬解的浏览器/模式下触发 `CODEC_H265_UNSUPPORTED` 并可一键切软解；
   - 设备断电/拔网线（含 `ChannelController.play` 点播超时场景）在 `streamInfo === null` 时仍在分屏槽位内触发 `DEVICE_OFFLINE_OR_POWER_OFF` 并显示最后在线时间；
   - 播放中途断网触发 `STREAM_INTERRUPTED`（退避重连 3 次后进入诊断态）；
   - WebRTC 拉不存在的流在 3 次退避后停止并提示切换 WS-FLV（无 100ms 死循环）；
   - 所有诊断弹窗、状态横幅、按钮字号经 DevTools 核验严格 $\ge 12\text{px}$；既有 `cloudRecord/player.vue` 回放页面及全站非播放 API 错误提示行为不受回归影响。
2. **1~5 秒可调缓冲有效性**：
   - 在 Jessibuca 播放状态下，调节缓冲至 `1s`、`3s`、`5s`，通过弱网限速/注入 2s 网络抖动（如 Chrome DevTools Network Throttling / Clumsy 丢包 5%+抖动 1500ms），`3s`/`5s` 档位下画面平滑无卡顿，`0s` 档位延迟最低；配置刷新页面后持久化保持。
3. **30~60 秒动态滚动缓存与 Fallback 可用性**：
   - **场景 A（本机刚看过后设备断电）**：正常播放 45 秒后断开摄像头电源 -> 弹窗提示“现场硬件网络断开或断电” -> 点击“播放上次缓存”可立即流畅回放断电前 30~45 秒画面（无第 0 片淘汰后不可播、无黑屏闪烁），顶部显示“离线缓存回放”及原始录制时间。
   - **场景 B（新浏览器/换电脑打开已断电的热流或云端录像通道，含 H.265）**：无本地 IndexedDB 缓存时，H.264 命中 L2 MP4 直播，**H.265 在非硬解浏览器下自动经 ZLM `loadMP4File` 软解起播**。
   - **场景 C（自动静默回退开关开启）**：开启开关后，打开断电通道直接自动起播缓存画面并在顶部常驻故障提示横幅，同时后台每 15s 探测一次恢复情况。
4. **资源安全边界与录制互斥（防 OOM / 防磁盘打满 / 防脏数据）**：
   - 浏览器 9 分屏持续播放 10 分钟（含多标签页并发），IndexedDB 占用严格 $\le 200\text{MB}$，旧切片自动清理；
   - 服务端模拟 30 路通道轮流点播，`HotStreamKeepalivePool` 严格限制保活并发 $\le 16$ 路，滚动缓存目录大小恒定在配额上限以内且不向 `wvp_cloud_record` 表写入脏记录；**已开启正式 `RecordPlan` 的通道在热流池接入与淘汰时，正式录像不中断、不报错**。

### 6.2 自动化与手工验证步骤

- **前端单测（`npm run test:unit`）**：
  - `faultDiagnostic.spec.js`：覆盖 7 类 `FaultCategory` 的输入映射与优先级判决；
  - `rollingCacheDb.spec.js`：覆盖 60s 窗口 FIFO 淘汰、单通道 30MB 上限与全局 200MB LRU 驱逐逻辑。
- **后端单测（`mvn test`）**：
  - `HotStreamKeepalivePoolTest`：验证 TTL 过期驱逐、最大并发 16 路 LRU 淘汰与并发线程安全；
  - `RollingCacheServiceTest`：验证 `HOT_ROLLING -> CLOUD_RECORD -> NONE` 三级降级查询逻辑。
- **端到端手工联调**：使用真实 GB28181 摄像机（含 H.264 与 H.265 通道各 1 路）执行断电、弱网抖动、跨浏览器切换与恢复重连全流程验收。
