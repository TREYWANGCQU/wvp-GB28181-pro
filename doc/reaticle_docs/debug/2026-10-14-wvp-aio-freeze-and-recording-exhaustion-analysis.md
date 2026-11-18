<!-- doc/reaticle_docs/debug/2026-10-14-wvp-aio-freeze-and-recording-exhaustion-analysis.md -->

# WVP All-in-One 业务服务假死与自动录像磁盘耗尽根因剖析与治理方案

本文档记录针对生产测试服务器（`root@192.168.254.16`）上 `wvp-aio` 容器服务假死、CPU 占满（727%）、Web 控制台与信令端口无响应现象的实地白盒排查取证全过程，剖析自动录像机制、切片事件雪崩与 JVM 堆内存硬编码瓶颈之间的因果链条，并提供确定性的现场救治、配置禁用与长效治理交付方案。

---

## 1 现场核查事实矩阵 (Production Verification Facts)

### 1.1 宿主机与容器运行时现状

| 观测维度 | 生产实测数据 | 现场判定 |
| :--- | :--- | :--- |
| **服务器环境** | UOS Server 20 (Linux 4.19.90), 8 核 CPU, 7.4GB 物理内存 | 系统底层稳定，整机物理内存空闲约 4.8GB |
| **容器基础信息** | ID `7e6e1fad97a4`, 镜像 `wvp-pro-aio:2.8.0`, `network_mode: host` | 采用宿主网络直通，已连续运行 7 天 |
| **容器负载** | **CPU 占用 727.83%**（接近跑满全部 8 核），内存使用 1.786 GiB | 出现极严重的 CPU 饥饿与线程死循环 |
| **端口队列** | `ss -tlpn`: 端口 `18080` 连接队列状态为 `LISTEN 101/100` | TCP 接收队列溢出，应用层完全失去建联能力 |
| **流媒体错误** | ZLMediaKit 大量上报 `hook http://127.0.0.1:18080/index/hook/on_server_keepalive 10000ms, failed[network err]:2(connection timed out)` | ZLM 无法向 WVP 上报保活与流状态 |

### 1.2 进程与线程微观白盒取证

通过在宿主机执行 `top -H -p 853774` 对 WVP Java 进程内部 78 个线程进行采样：

```text
  PID USER      PR  NI    VIRT    RES    SHR S  %CPU  %MEM     TIME+ COMMAND
853776 root      20   0 2929660   1.4g  17048 R  75.0  19.8   1002:00 GC Thread#0
853797 root      20   0 2929660   1.4g  17048 S  64.3  19.8   1001:45 GC Thread#1
853798 root      20   0 2929660   1.4g  17048 R  64.3  19.8   1002:26 GC Thread#2
853796 root      20   0 2929660   1.4g  17048 S  60.7  19.8   1002:06 GC Thread#3
853799 root      20   0 2929660   1.4g  17048 R  57.1  19.8   1002:25 GC Thread#4
853802 root      20   0 2929660   1.4g  17048 R  57.1  19.8   1003:08 GC Thread#5
853803 root      20   0 2929660   1.4g  17048 R  57.1  19.8   1002:21 GC Thread#6
853795 root      20   0 2929660   1.4g  17048 R  53.6  19.8   1002:10 GC Thread#7
```

- **确凿证据**：吃满全部 CPU 算力的并非业务业务线程，而是 **8 个 G1 垃圾回收工作线程（GC Thread）**，单线程 CPU 占用 60% ~ 75%，每个 GC 线程累计耗时均已超过 **1002 分钟（连续空转 GC 超过 16.7 小时）**。
- **状态定性**：JVM 已陷入典型的 **Full GC 死亡循环 / 活锁（GC Liveloop）**，应用线程处于全局长时间挂起（Stop-The-World），导致全部网络 I/O 超时。

### 1.3 磁盘与录像资产核查

| 核查对象 | 实际占用与计数 | 关键细节 |
| :--- | :--- | :--- |
| **磁盘整体空间** | `/mnt/data` (492G) 已用 378G，剩余可用 **89G** (81%) | 物理磁盘未满盘（未发生 ENOSPC 文件写满阻塞） |
| **录像物理目录** | `/mnt/data/docker_wvp_aio/aio-data/data/record` 占用 **356 GB** | 占到了全磁盘已用空间的 94% |
| **录像切片数量** | 共计 **53,946 个 MP4 切片文件** | 覆盖 151 个 RTP 国标通道、243 个 ONVIF 通道 |
| **数据库记录** | `wvp_cloud_record` 表累计 **54,659 行** | 平均切片文件大小 5MB~11MB，切片时长 20s~45s |
| **录像休克拐点** | 最新生成的切片文件时间为 `2026-10-13 18:13:22` | 与 GC 活锁累计 16.7 小时发生的时间高度吻合 |

---

## 2 根因因果链深度剖析 (Root Cause Breakdown)

```
[默认缺省配置]                          [通道拉流点播]
application.yml 未显式覆盖 user-settings    现场拉起近 400 路 RTP/ONVIF 视频流
          │                                         │
          ▼                                         ▼
UserSetting.recordSip=TRUE (默认静默激活)    WVP on_publish 下发 enable_mp4=true
          │                                         │
          └─────────────────┬───────────────────────┘
                            ▼
              ZLMediaKit 启动全通道 MP4 切片录像
                            │
              ┌─────────────┴─────────────┐
              ▼                           ▼
      磁盘空间被剧烈侵蚀           高频生成切片文件 (30s/个)
      (累积 356GB, 5.3万文件)      (400路流每分钟产生数百个切片)
                                          │
                                          ▼
                                ZLM 触发 on_record_mp4 WebHook
                                          │
                                          ▼
                                WVP 异步事件分发与 DB 批量入库
                                (@Async MediaRecordMp4Event)
                                          │
    [内存硬编码上限]                       ▼
    entrypoint.sh 限制 -Xmx512m ──► JVM 堆内存不堪重负被打满
                                          │
                                          ▼
                                触发 G1 Full GC 死亡循环
                                (8 个 GC 线程空转，CPU 飙至 728%)
                                          │
                                          ▼
                            18080 端口请求堆积，全业务假死
```

### 2.1 隐蔽触发点：默认全局静默开启录像
在工程代码 `com.genersoft.iot.vmp.conf.UserSetting` 中定义如下：
```java
// src/main/java/com/genersoft/iot/vmp/conf/UserSetting.java
@ConfigurationProperties(prefix = "user-settings", ignoreInvalidFields = true)
public class UserSetting {
    private Boolean recordPushLive = Boolean.TRUE; // 默认推流录制开启
    private Boolean recordSip = Boolean.TRUE;      // 默认国标录制开启
}
```
生产环境挂载的 `aio-data/config/application.yml` 中**完全没有定义 `user-settings` 配置节**。因此代码采用类字段默认值 `TRUE`。在前端或第三方调用点播（包括 ONVIF RTSP 拉流与国标 RTP 收流）时，WVP 在 `on_publish` 鉴权 Hook 返回中直接透传 `enable_mp4=true`，迫使 ZLMediaKit 对全部点播通道进行持久化切片落盘。

### 2.2 事件雪崩：切片 Hook 对业务总线的冲击
现场接入了 891 个通道，活跃拉流近 400 路。在默认切片参数下，每 20~40 秒即产生一个切片，平均每秒有数十个 `on_record_mp4` Hook 请求打入 WVP 端口 `18080`：
1. `ZLMHttpHookListener.java:onRecordMp4` 接收 HTTP 请求；
2. 构建 `MediaRecordMp4Event` 事件并在 Spring 上下文中发布；
3. `CloudRecordServiceImpl.java:onApplicationEvent` 以 `@Async` 异步入库并写入 `wvp_cloud_record` 表。
这使得堆内存中短时间内堆积了大量切片事件对象、数据库连接及 MyBatis 映射缓存。

### 2.3 致命瓶颈：启动容器 JVM 堆上限被硬编码为 512MB
检查容器主启动脚本 `/usr/local/bin/entrypoint.sh`：
```sh
/opt/java-runtime/bin/java \
    -Djava.security.egd=file:/dev/./urandom \
    -Xms256m \
    -Xmx512m \
    -XX:+UseG1GC \
    -jar /opt/wvp/wvp.jar \
    --spring.config.location=/opt/wvp/config/application.yml &
```
- **严重失衡**：宿主机配备了 7.4GB 内存，整机剩余超 4.8GB，但 WVP 进程被硬编码限制在 **512MB**；
- 当活跃通道数与录像并发增长到数百路时，512MB 堆内存瞬间越过老年代阈值，G1 收集器无法通过并发标记释放足够的连续内存，被迫进入单线程/全核并行 Full GC 循环，业务线程完全被剥夺调度，导致业务卡死。

---

## 3 解决方案与落地步骤 (Operational Remediation Plan)

### 3.1 步骤 1：在业务配置中显式关闭自动录像
进入生产服务器 `/root/data/docker_wvp_aio/aio-data/config/application.yml`（或对应宿主挂载目录 `/mnt/data/docker_wvp_aio/aio-data/config/application.yml`），在文件末尾追加 `user-settings` 节点：

```yaml
# /mnt/data/docker_wvp_aio/aio-data/config/application.yml
user-settings:
  # 彻底关闭国标点播/回放自动录制 (阻断点播即落盘)
  record-sip: false
  # 彻底关闭推流直播自动录制
  record-push-live: false
```

> **机理保证**：配置后，WVP 在接收通道推流鉴权（`on_publish`）时将透传 `enable_mp4=false`，ZLMediaKit 将不再生成任何 MP4 切片，从根本上切断磁盘与事件源头。

### 3.2 步骤 2：解开 JVM 内存枷锁并支持动态配置
通过在宿主 `/root/data/docker_wvp_aio/docker-compose.yml` 中向容器注入 JVM 标准环境变量 `JAVA_TOOL_OPTIONS`，无需重编镜像即可覆盖 JVM 默认参数：

```yaml
# /root/data/docker_wvp_aio/docker-compose.yml
version: '3.5'

services:
  wvp-aio:
    image: wvp-pro-aio:2.8.0
    container_name: wvp-aio
    restart: always
    environment:
      TZ: Asia/Shanghai
      # 动态扩容 JVM 堆内存至 3GB，释放宿主机空闲算力
      JAVA_TOOL_OPTIONS: "-Xms1024m -Xmx3072m -XX:+UseG1GC"
    volumes:
      - ./aio-data/config/application.yml:/opt/wvp/config/application.yml
      - ./aio-data/config/zlm.ini:/opt/media/conf/config.ini
      - ./aio-data/config/redis.conf:/etc/redis.conf
      - ./aio-data/data/mysql:/var/lib/mysql
      - ./aio-data/data/record:/opt/media/bin/www/record
      - ./aio-data/logs/wvp:/opt/wvp/logs
      - ./aio-data/logs/media:/opt/media/log
      - ./aio-data/logs/mysql:/var/log/mysql
    network_mode: host
```

> **兼容性说明**：OpenJDK / HotSpot 虚拟机会自动优先合并并应用 `JAVA_TOOL_OPTIONS` 中的 `-Xmx3072m`，生效后最大堆由 512MB 跃升为 3GB，彻底摆脱低内存 GC 活锁风险。

### 3.3 步骤 3：释放 356GB 磁盘空间与清理陈旧数据
在宿主机终端按顺序执行以下指令，瞬间回收 356GB 磁盘并清理积压日志：

```bash
# 1. 物理清理无用的历史录像文件 (预计释放 356GB)
rm -rf /mnt/data/docker_wvp_aio/aio-data/data/record/*

# 2. 清空数据库中已无物理文件的云录像索引表
docker exec -i wvp-aio mysql -u root -e "TRUNCATE TABLE wvp.wvp_cloud_record;"

# 3. 校验清理后磁盘剩余空间
df -h /mnt/data
```

### 3.4 步骤 4：重启容器并执行服务复活门禁验收
```bash
# 重启容器使新配置与 JVM 参数生效
docker restart wvp-aio

# 验证门禁 1: 检查端口是否恢复监听且无阻塞
ss -tlpn | grep 18080

# 验证门禁 2: 检查 CPU 是否恢复至正常水平 (应 < 15%)
docker stats --no-stream wvp-aio

# 验证门禁 3: 测试 Web 控制台 HTTP 响应
curl -I http://127.0.0.1:18080/
```

---

## 4 长效工程治理建议 (Long-term Governance)

1. **镜像脚本参数化规范**：
   - 优化 `docker/aio/entrypoint.sh`，将 Java 启动命令改造为优先采纳外部传入的环境变量：
     ```sh
     JVM_OPTS="${JVM_OPTS:- -Xms512m -Xmx2048m -XX:+UseG1GC}"
     /opt/java-runtime/bin/java $JVM_OPTS -jar /opt/wvp/wvp.jar ...
     ```
2. **默认模板安全防御（Safe Default Configuration）**：
   - 随包发布的 `docker/aio/conf/application-aio.yml` 模板应默认显式将 `user-settings.record-sip` 及 `record-push-live` 设置为 `false`，遵循“**按需开启、默认节约**”的安全生产原则，防止新部署集群在未知情下被自动录像塞满磁盘。
3. **录像生命周期自动轮转机制**：
   - 若业务确实需要启用录像，应在宿主机设置定时清理 Cron 脚本或启用 Assist 服务的清理任务，限制录像目录最大磁盘配额或自动轮转删除超过 $N$ 天的切片文件。
