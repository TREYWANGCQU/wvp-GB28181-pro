# 第三方平台接入 WVP 视频流说明文档

本文档面向需要将 WVP-GB28181-Pro（以下简称 WVP）管理的视频流（含国标 GB/T 28181 设备、RTSP/RTMP 拉流代理、主动推流、ONVIF/JT1078 通道）接入至第三方业务平台、AI 分析平台、播放器或上级国标平台的开发与运维人员。

---

## 1. 架构与接入模式选型

WVP 采用**信令控制面与流媒体数据面分离**的架构：WVP 负责设备注册、通道管理、SIP 信令调度与权限控制；ZLMediaKit（ZLM）或 ABLMediaServer 负责 RTP 收流、协议转换与媒体分发。

第三方平台接入 WVP 视频流主要有以下三种方式：

| 接入模式 | 适用场景 | 交互协议 | 鉴权方式 | 优缺点 |
| :--- | :--- | :--- | :--- | :--- |
| **模式一：HTTP REST API 点播**（推荐） | 业务系统、Web 大屏、App、AI 视频分析平台 | HTTP/HTTPS 控制 + FLV / WS-FLV / HLS / FMP4 / RTSP / RTMP / WebRTC 播放 | `api-key` 或 JWT `access-token` | 能力最全，可获取完整协议地址、编码信息及回放控制 |
| **模式二：ZLM 直连自动点播** | 仅支持配置固定拉流 URL 的第三方播放器、NVR 或边缘盒子 | 直接请求 ZLM 流媒体 URL | `app=rtp` 直接放行；非 `rtp` 流按需校验 `callId` | 无需先调 WVP 点播接口，但无前置通道状态校验与丰富元数据 |
| **模式三：GB/T 28181 国标级联** | 第三方平台本身为国标上级平台（如海康/大华/EasyGBS/另一套 WVP） | SIP (GB/T 28181-2016) + RTP/PS | SIP Digest 认证 + 通道共享白名单 | 符合国标规范，跨平台互通性好，支持目录同步与上下级点播 |

---

## 2. 模式一：HTTP REST API 点播取流（推荐）

### 2.1 接口鉴权机制

WVP 默认开启接口鉴权（`user-settings.interface-authentication: true`，定义于 `UserSetting.java`）。第三方平台在调用业务接口前需通过以下任一方式完成鉴权（实现逻辑见 `JwtAuthenticationFilter.java` 与 `WebSecurityConfig.java`）：

#### 方式 A：使用长期 `api-key`（推荐服务端对接）

1. 管理员登录 WVP 后，调用 `POST /api/userApiKey/add`（或通过前端「用户管理 -> ApiKey 管理」）为指定用户创建 `api-key`：
   - 必传参数：`userId`（目标用户 ID）。
   - 可选参数：`app`、`remark`、`expiresAt`（格式 `yyyy-MM-dd HH:mm:ss`，不传表示永不过期）、`enable`（**默认 `false`，创建即启用需传 `enable=true`**，或后续调用 `POST /api/userApiKey/enable`）。
   - 该接口返回空数据（`data: null`），创建后需调用 `GET /api/userApiKey/userApiKeys?page=1&count=15` 或在前端管理页面获取生成的 `apiKey` 字符串。
2. 第三方平台在后续所有 HTTP 请求的 Header 中携带：
   ```http
   api-key: <生成的ApiKey字符串>
   ```

#### 方式 B：使用 JWT `access-token`

1. 调用登录接口获取令牌（默认有效期为 **30 分钟**，见 `JwtUtils.EXPIRATION_TIME`）：
   - **接口**：`POST /api/user/login` 或 `GET /api/user/login`
   - **参数**：`username`（用户名）、`password`（**32 位小写 MD5 加密后的密码**）
   - **响应**：从响应体 `data.accessToken` 或响应头 `access-token` 中提取令牌。
2. 后续请求通过以下任一位置传递令牌：
   - **HTTP Header**（推荐）：`access-token: <token>`
   - **URL Query 参数**：`?access-token=<token>`
   - **WebSocket 握手**：`sec-websocket-protocol: <token>`

> [!WARNING]
> **默认密码访问限制**：携带有效 `access-token` 或 `api-key` 请求接口时，若当前用户仍使用系统默认密码（`defaultPassword == true`），`JwtAuthenticationFilter` 将拦截除 `/api/user/login`、`/api/user/changePassword` 和 `/api/user/logout` 之外的认证接口并返回 `HTTP 403`。对接前请先修改默认密码。

#### 方式 C：内网免鉴权或局部放行（仅限受信内网）

在 `application.yml` 中配置：
- 全局关闭鉴权：`user-settings.interface-authentication: false`
- 或配置放行白名单：`user-settings.interface-authentication-excludes`（如 `/api/play/start/**`）

---

### 2.2 统一响应结构

除 `/api/v1/**` 兼容接口、`/index/hook/**` 及文件/Protobuf 接口外，WVP 所有接口均由 `GlobalResponseAdvice` 统一包装为 `WVPResult`：

```json
{
  "code": 0,
  "msg": "成功",
  "data": { ... }
}
```
- `code == 0` 表示成功；非 `0`（如 `100`、`400`、`401`、`500`）表示业务或系统异常。

---

### 2.3 核心接入流程

```text
第三方平台                           WVP-GB28181-Pro                      ZLMediaKit / 设备
   |                                        |                                     |
   |-- 1. GET /api/common/channel/list ---->| (查询可用通道与 channelId / 国标编码)  |
   |<-- 返回通道列表 ------------------------|                                     |
   |                                        |                                     |
   |-- 2. GET /api/play/start/{dev}/{ch} -->|                                     |
   |      (或 /api/common/channel/play)     |-- SIP INVITE / 拉流通知 ----------->|
   |                                        |<-- RTP/媒体流注册完成 ---------------|
   |<-- 3. 返回 StreamContent (多协议URL) ---|                                     |
   |                                        |                                     |
   |-- 4. 播放器/算法端拉取 FLV/RTSP/RTC ----------------------------------------->|
   |                                        |                                     |
   |-- 5. GET /api/play/stop/{dev}/{ch} --->| (可选：主动停止；或依赖无人观看自动释放) |
```

#### 第一步：获取设备与通道标识

WVP 提供两套查询接口，按业务需求二选一：

1. **按国标设备维度查询**（`DeviceQuery.java`）：
   - 设备列表：`GET /api/device/query/devices?page=1&count=15`
   - 设备下通道列表：`GET /api/device/query/devices/{deviceId}/channels?page=1&count=15`
2. **按全局统一通道维度查询**（`ChannelController.java`，推荐，可同时覆盖国标、拉流代理、推流、ONVIF、JT1078 通道）：
   - 通道列表：`GET /api/common/channel/list?page=1&count=15`
   - 单通道详情：`GET /api/common/channel/one?id={channelId}`

#### 第二步：发起实时点播

- **方式 1（国标设备点播，`PlayController.java`）**：
  ```http
  GET /api/play/start/{deviceId}/{channelId}
  ```
  - `deviceId`：设备国标编号（20 位）
  - `channelId`：通道国标编号（20 位）

- **方式 2（全局统一通道点播，`ChannelController.java`，支持所有源类型）**：
  ```http
  GET /api/common/channel/play?channelId={id}
  ```
  - `channelId`：通道数据库自增主键 `id`

- **方式 3（EasyGBS/LiveGBS 兼容接口，`ApiStreamController.java`）**：
  ```http
  GET /api/v1/stream/start?serial={deviceId}&code={channelId}
  ```
  - 该接口直接返回兼容格式的平铺 JSON（含 `StreamID`、`FLV`、`WS_FLV`、`RTMP`、`RTSP` 等字段），不经过 `WVPResult` 包装。

#### 第三步：解析 `StreamContent` 播放地址

点播成功后，`data` 字段返回 `StreamContent` 对象（定义于 `StreamContent.java`）：

```json
{
  "code": 0,
  "msg": "成功",
  "data": {
    "app": "rtp",
    "stream": "34020000001320000001_34020000001320000001",
    "flv": "http://192.168.1.100:80/rtp/34020000001320000001_34020000001320000001.live.flv",
    "https_flv": "https://192.168.1.100:443/rtp/34020000001320000001_34020000001320000001.live.flv",
    "ws_flv": "ws://192.168.1.100:80/rtp/34020000001320000001_34020000001320000001.live.flv",
    "wss_flv": "wss://192.168.1.100:443/rtp/34020000001320000001_34020000001320000001.live.flv",
    "fmp4": "http://192.168.1.100:80/rtp/34020000001320000001_34020000001320000001.live.mp4",
    "ws_fmp4": "ws://192.168.1.100:80/rtp/34020000001320000001_34020000001320000001.live.mp4",
    "hls": "http://192.168.1.100:80/rtp/34020000001320000001_34020000001320000001/hls.m3u8",
    "ts": "http://192.168.1.100:80/rtp/34020000001320000001_34020000001320000001.live.ts",
    "rtmp": "rtmp://192.168.1.100:1935/rtp/34020000001320000001_34020000001320000001",
    "rtsp": "rtsp://192.168.1.100:554/rtp/34020000001320000001_34020000001320000001",
    "rtc": "http://192.168.1.100:80/index/api/webrtc?app=rtp&stream=34020000001320000001_34020000001320000001&type=play",
    "mediaServerId": "FQ35y8V..."
  }
}
```

> [!NOTE]
> 若流媒体节点配置了转码后缀（`transcodeSuffix`），外层 `stream` 字段会追加 `_{transcodeSuffix}` 后缀（但外层 `flv`/`rtsp` 等 URL 仍为原始流地址），而 `transcodeStream` 对象中携带完整的转码后流地址。第三方平台应优先读取 `transcodeStream`（若非空）中的播放地址。

#### 第四步：停止点播与资源释放

- **按需自动释放（默认开启）**：当 `user-settings.stream-on-demand: true` 时，ZLM 在所有播放端断开且超过无人观看阈值后，会通过 Hook 通知 WVP 自动向设备发送 `BYE` 停止推流。
- **主动停止点播**：
  - 国标点播停止：`GET /api/play/stop/{deviceId}/{channelId}`
  - 全局通道停止：`GET /api/common/channel/play/stop?channelId={id}`

---

### 2.4 录像回放与控制接口

| 操作 | 国标接口 (`PlaybackController`) | 全局通道接口 (`ChannelController`) | 说明 |
| :--- | :--- | :--- | :--- |
| 查询录像 | `GET /api/gb_record/query/{deviceId}/{channelId}?startTime=...&endTime=...` | `GET /api/common/channel/playback/query?channelId={id}&startTime=...&endTime=...` | 时间格式 `yyyy-MM-dd HH:mm:ss` |
| 开始回放 | `GET /api/playback/start/{deviceId}/{channelId}?startTime=...&endTime=...` | `GET /api/common/channel/playback?channelId={id}&startTime=...&endTime=...` | 返回 `StreamContent` |
| 停止回放 | `GET /api/playback/stop/{deviceId}/{channelId}/{stream}` | `GET /api/common/channel/playback/stop?channelId={id}&stream={stream}` | 需传入回放返回的 `stream` |
| 暂停 / 恢复 | `GET /api/playback/pause/{streamId}` / `resume/{streamId}` | `GET /api/common/channel/playback/pause` / `resume?channelId={id}&stream={stream}` | 全局接口需传 `channelId` 与 `stream` |
| 拖动 / 倍速 | `GET /api/playback/seek/{streamId}/{seekTime}` / `speed/{streamId}/{speed}` | `GET /api/common/channel/playback/seek?channelId={id}&stream={stream}&seekTime={seekTime}` / `speed?channelId={id}&stream={stream}&speed={speed}` | `seekTime` 单位为秒；倍速支持 `0.25`/`0.5`/`1`/`2`/`4`/`8` |

---

### 2.5 播放协议选型建议

| 播放协议 | `StreamContent` 字段 | 典型延迟 | 适用端与场景 |
| :--- | :--- | :--- | :--- |
| **WS-FLV / HTTP-FLV** | `ws_flv` / `flv`（HTTPS 下用 `wss_flv` / `https_flv`） | 0.5 ~ 2 s | **Web 浏览器首推**（jessibuca / flv.js / mpegts.js），兼容性与延迟均衡 |
| **WebRTC** | `rtc` / `rtcs` | < 500 ms | 超低延迟网页播放、双向语音对讲/喊话场景 |
| **WS-FMP4 / HTTP-FMP4** | `ws_fmp4` / `fmp4` | 0.5 ~ 2 s | 支持 H.265 的现代浏览器硬解播放 |
| **RTSP / RTMP** | `rtsp` / `rtmp` | 0.5 ~ 1.5 s | **AI 算法抽帧（OpenCV / FFmpeg）、VLC、硬件解码器** |
| **HLS** | `hls` / `https_hls` | 5 ~ 15 s | 移动端 Safari / 微信小程序原生 `<video>` 标签 |

---

## 3. 模式二：ZLMediaKit 直连自动点播

若第三方系统（如某些算法盒子、只支持填静态 RTSP/FLV 地址的播放器）无法在播放前先调用 WVP REST API，可启用 WVP 的**自动点播**机制。

### 3.1 开启条件与原理

1. 在 WVP 配置文件中开启自动点播，并确保已启用多端口 RTP 模式且 ZLM 节点已在 WVP 中在线注册：
   ```yaml
   media:
     rtp:
       enable: true
   user-settings:
     auto-apply-play: true
   ```
2. 当第三方直接向 ZLM 请求流地址且该流尚未拉起时，ZLM 触发 `/index/hook/on_stream_not_found` 回调至 WVP（`ZLMHttpHookListener.onStreamNotFound`）。
3. WVP 捕获 `MediaNotFoundEvent`，由对应服务处理：
   - **国标通道**（`PlayServiceImpl.onApplicationEvent`）：解析 `app` 和 `stream`，校验设备在线后自动向前端设备发起点播或回放。
   - **拉流代理 / JT1078**（`StreamProxyServiceImpl` / `jt1078PlayServiceImpl`）：同样监听该事件（拉流代理需开启 `enableDisableNoneReader`），按配置的 `app` / `stream` 触发自动拉流。

### 3.2 流地址命名规范

国标通道直连地址必须严格遵循以下规则（`app` 固定为 `rtp`；拉流代理则使用其配置的 `app` 与 `stream`）：

- **实时预览**：
  `stream` 格式为 `{deviceId}_{channelId}`
  - RTSP 示例：`rtsp://<ZLM_IP>:554/rtp/34020000001320000001_34020000001320000001`
  - HTTP-FLV 示例：`http://<ZLM_IP>:80/rtp/34020000001320000001_34020000001320000001.live.flv`
  - HLS 示例：`http://<ZLM_IP>:80/rtp/34020000001320000001_34020000001320000001/hls.m3u8`

- **录像回放**：
  `stream` 格式为 `{deviceId}_{channelId}_{yyyyMMddHHmmss}_{yyyyMMddHHmmss}`（共 4 段下划线分隔，起止时间均为 14 位数字）
  - RTSP 示例：`rtsp://<ZLM_IP>:554/rtp/34020000001320000001_34020000001320000001_20261118090000_20261118100000`

### 3.3 播放鉴权说明

ZLM 在收到播放请求时会回调 `/index/hook/on_play`，由 `MediaServiceImpl.authenticatePlay` 处理：
- 当 `app` 为 `rtp`（国标流）时，默认直接放行。
- 当 `app` 为非 `rtp`（如拉流代理或第三方推流）且 Redis 中记录了该流的 `StreamAuthorityInfo.callId` 时，播放 URL 需携带查询参数 `?callId=<callId>`，否则将返回 `401 Unauthorized`。

---

## 4. 模式三：GB/T 28181 国标级联接入

当第三方平台本身是符合 **GB/T 28181-2016** 的上级监控平台时，WVP 可作为下级平台向上级注册并推送视频流（相关接口见 `PlatformController.java`）。

### 4.1 配置步骤

1. **获取 WVP 本级国标配置**（供上级平台录入下级设备信息）：
   - 调用 `GET /api/platform/server_config` 或查看页面「国标级联」中的本级 `username`（国标编码）、`deviceIp`、`devicePort`。
2. **添加上级平台**：
   - 在 WVP 前端「国标级联 -> 添加」或调用 `POST /api/platform/add`，填写：
     - `name`（必填）：上级平台名称
     - `serverGBId`（必填） / `serverGBDomain`（选填，默认取 `serverGBId` 前 6 位）：上级平台国标编码与域编码
     - `serverIp`（必填） / `serverPort`（必填，`1~65534`）：上级平台 SIP 信令 IP 与端口
     - `deviceGBId`（必填）：WVP 作为下级向该上级注册时使用的国标编号
     - `username` / `password`：SIP 认证用户名与密码
     - `transport`：信令传输协议（`UDP` 或 `TCP`）
     - `expires`（默认 3600 秒）与 `keepTimeout`（默认 60 秒，建议满足 `心跳周期 × 3 < 注册周期`）
     - `characterSet`：消息体编码（国标 2016 默认 `GB2312`，部分平台需 `UTF-8`）
     - `rtcp`：若上级流传输使用 UDP，建议开启 RTCP 保活以检测异常断流。
3. **共享通道给上级平台**：
   - 在「通道共享」中将需要暴露的通道（支持国标通道、拉流代理通道、推流通道）关联至该上级平台，可按需为共享通道指定别名与自定义国标编码。
4. **验证上线与点播**：
   - 级联列表状态显示为「在线」且目录订阅图标点亮后，第三方上级平台即可收到通道目录（`CATALOG`），并直接下发国标 `INVITE` 拉取实时流或历史回放流。

---

## 5. 关键配置与网络放行清单

### 5.1 流地址 IP 映射配置

在容器化部署、NAT 映射或公私网混合场景下，WVP 默认使用 `media.stream-ip` 拼接返回给第三方的播放地址。常见调整项（`application.yml`）：

- `media.stream-ip`：直接配置为第三方平台可访问到的媒体服务器 IP 或域名。
- `user-settings.use-source-ip-as-stream-ip: true`：**仅当 WVP 与 ZLM 部署在同一台机器**时建议开启；开启后，WVP 会提取接口请求 URL 中的 `Host` 覆盖返回流地址中的 IP，从而同时兼容内网和公网访问。需注意：若前端挂有反向代理且未透传公网 `Host` 头（如代理转发至 `127.0.0.1`），会导致返回内网 IP；且该配置仅对 REST API 点播有效，对模式二（ZLM 直连）无效。

### 5.2 超时与按需拉流

- `user-settings.play-timeout`：点播/回放等待媒体流就绪的超时时间，默认 `10000` 毫秒。若设备网络较慢或经多层级联，可适当调大。
- `user-settings.stream-on-demand`：默认 `true`（有人观看拉流，无人观看自动释放）。若第三方需要常驻推流且不允许无人观看断开，可设为 `false`。

### 5.3 防火墙端口放行参考

| 服务 | 默认端口 | 协议 | 用途 |
| :--- | :--- | :--- | :--- |
| WVP HTTP API | `18080` | TCP | 第三方平台调用 REST API |
| WVP SIP 信令 | `5060` | UDP / TCP | 国标设备注册与国标级联信令交互 |
| ZLM HTTP / WS | `80`（或自定义端口） | TCP | HTTP-FLV / WS-FLV / HLS / FMP4 / WebRTC 信令 |
| ZLM HTTPS / WSS | `443`（或配置 SSL 端口） | TCP | 加密流播放 |
| ZLM RTSP / RTMP | `554` / `1935` | TCP | RTSP / RTMP 拉流播放 |
| ZLM RTP 收流端口 | `30000-30500`（`media.rtp.port-range`） | UDP / TCP | 接收前端设备推流 |
| ZLM RTP 级联发流端口 | `50502-50506`（`media.rtp.send-port-range`） | UDP / TCP | 国标级联向上级平台发流（建议不与收流端口重合） |

---

## 6. 常见问题排查

1. **调用接口返回 `401` 或 `403`**
   - 检查是否漏传 `api-key` 或 `access-token` 请求头。
   - 使用 `access-token` 时注意默认 **30 分钟**过期，需定时刷新或改用长期 `api-key`。
   - 返回 `403` 请确认登录账号是否仍为默认密码未修改。
2. **点播接口返回 `点播超时`（code=100）**
   - 检查设备与通道是否处于在线状态。
   - 检查 `media.sdp-ip` 是否误配为 `127.0.0.1` 或不可达内网 IP，导致设备无法将 RTP 流推送到 ZLM。
   - 检查防火墙是否放行 `media.rtp.port-range`（如 `30000-30500`）的 UDP/TCP 端口。
3. **接口返回的播放 URL 是内网 IP，第三方外网无法播放**
   - 检查 `media.stream-ip` 配置，或在同机部署时开启 `user-settings.use-source-ip-as-stream-ip: true`。
   - 若使用 Nginx 反向代理，建议在代理层统一转发 ZLM 流媒体路径，或由第三方平台替换返回 URL 中的 `host:port` 为网关出口地址。
4. **直连 ZLM URL 无法触发自动点播**
   - 确认 `user-settings.auto-apply-play` 与 `media.rtp.enable` 均已设为 `true`，且 ZLM 节点已在 WVP 中在线注册。
   - 确认 ZLM 的 `hook` 已正确指向 WVP（`/index/hook/on_stream_not_found`），且国标通道 `stream` 名称严格符合 `deviceId_channelId`（或 4 段回放）格式。
