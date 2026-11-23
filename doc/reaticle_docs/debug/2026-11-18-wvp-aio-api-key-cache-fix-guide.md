# WVP-AIO Docker 部署更新说明：修复 `userApiKey` 缓存缺失导致无法创建 API Key

## 1. 问题背景与原因定位

在调用 `POST /api/userApiKey/add` 创建 API Key 时，服务端返回业务异常：

```json
{"code": 100, "msg": "Cannot find cache named 'userApiKey' for Builder[public int com.genersoft.iot.vmp.service.impl.UserApiKeyServiceImpl.reset(java.lang.Integer,java.lang.String)] caches=[userApiKey] ...", "data": null}
```

复查 `GET /api/userApiKey/userApiKeys?page=1&count=20` 仍返回 `total: 0`。

经核验，原因为：
1. `UserApiKeyServiceImpl` 中的 `getUserApiKeyById`、`enable`、`disable`、`remark`、`delete`、`reset` 均依赖名为 `userApiKey` 的 Spring Cache。
2. `UserApiKeyController.add` 标注了 `@Transactional`：在先执行 `addApiKey` 插入 `api_key = null` 的记录后，紧接着调用 `reset` 触发 `@CacheEvict(cacheNames = "userApiKey", key = "#id")`。当 `CacheManager.getCache("userApiKey")` 返回 `null` 时抛出 `IllegalArgumentException`，导致事务回滚，数据库中无法保留记录。
3. 模板配置 [application-aio.yml](file:///d:/offices/Github/wvp-GB28181-pro/docker/aio/conf/application-aio.yml) 中仅配置了 `spring.data.redis`，未像 [application-docker.yml](file:///d:/offices/Github/wvp-GB28181-pro/src/main/resources/application-docker.yml#L7-L8) 一样显式声明 `spring.cache.type: redis`。若运行期生效的配置中缓存管理器未启用动态缓存或通过 `spring.cache.cache-names` 限定了不含 `userApiKey` 的白名单，所有 API Key 管理接口均会触发该异常。

---

## 2. AIO 容器配置加载机制

根据 [docker-compose.aio.yml](file:///d:/offices/Github/wvp-GB28181-pro/docker/docker-compose.aio.yml) 与 [entrypoint.sh](file:///d:/offices/Github/wvp-GB28181-pro/docker/aio/entrypoint.sh)：

- **挂载路径**：`./aio-data/config/application.yml:/opt/wvp/config/application.yml`
- **自愈逻辑**：若宿主机未挂载 `/opt/wvp/config/application.yml`，容器启动时会自动从 `/opt/wvp/templates/application-aio.yml` 复制一份到 `/opt/wvp/config/application.yml`。
- **启动参数**：WVP-PRO 进程通过 `--spring.config.location=/opt/wvp/config/application.yml` 加载配置。

因此，更新已部署的 `wvp-aio` 容器**无需重新编译 Java 代码**，只需更新挂载配置并重启容器即可生效。

---

## 3. 已部署 `wvp-aio` 容器更新步骤

### 方式 A：宿主机已挂载配置（推荐，对应 `docker-compose.aio.yml`）

1. **编辑宿主机配置文件** `./aio-data/config/application.yml`，在 `spring:` 节点下显式补充 `cache.type: redis`（并确认未设置不包含 `userApiKey` 的 `spring.cache.cache-names`）：

```yaml
# ./aio-data/config/application.yml
spring:
  application:
    name: wvp-pro-aio
  profiles:
    active: aio
  cache:
    type: redis
  data:
    redis:
      host: 127.0.0.1
      port: 6379
      password: ""
      database: 0
```

2. **重启容器使配置生效**：

```bash
docker compose -f docker-compose.aio.yml restart wvp-aio
```

### 方式 B：未挂载宿主机配置（使用容器内默认注入配置）

> **注意**：若未挂载卷，仅修改容器内部文件会在容器删除重建（`docker compose down && up`）后失效，建议后续迁移至方式 A。

1. **检查容器内配置文件**：

```bash
docker exec -it wvp-aio cat /opt/wvp/config/application.yml
```

2. **在容器内补充 `spring.cache.type: redis`**：

```bash
docker exec -it wvp-aio sh -c 'cp /opt/wvp/config/application.yml /opt/wvp/config/application.yml.bak'
# 编辑 /opt/wvp/config/application.yml，在 spring: 下添加：
#   cache:
#     type: redis
```

3. **重启容器**：

```bash
docker restart wvp-aio
```

---

## 4. 源码与镜像模板同步（用于后续重新构建镜像）

若需重新构建 `wvp-aio` 镜像，建议同步更新仓库中的 AIO 模板配置 [application-aio.yml](file:///d:/offices/Github/wvp-GB28181-pro/docker/aio/conf/application-aio.yml#L5-L16)，在 `spring:` 下加入：

```yaml
# docker/aio/conf/application-aio.yml
spring:
  application:
    name: wvp-pro-aio
  profiles:
    active: aio
  cache:
    type: redis
  data:
    redis:
```

（开发环境配置 [application-dev.yml](file:///d:/offices/Github/wvp-GB28181-pro/src/main/resources/application-dev.yml#L5-L8) 已同步完成该项更新。）

---

## 5. 更新后验证步骤

1. **查看容器日志**，确认 WVP 正常启动且无 Redis/Cache 报错：

```bash
docker logs -f --tail 100 wvp-aio
```

2. **重新创建 API Key**（需携带管理员 `access-token`）：

```bash
curl -X POST "http://<Host-IP>:18080/api/userApiKey/add?userId=1&enable=true&remark=prototype-screen" \
  -H "access-token: <ADMIN_ACCESS_TOKEN>"
```

预期返回 HTTP 200 且 `code` 为 `0`（非 `100`）。

3. **复查持久化列表**：

```bash
curl -X GET "http://<Host-IP>:18080/api/userApiKey/userApiKeys?page=1&count=20" \
  -H "access-token: <ADMIN_ACCESS_TOKEN>"
```

预期返回 `total >= 1`，且列表中包含刚生成的 `apiKey` 字符串。

4. **可选：验证其他 API Key 管理接口**：

调用 `POST /api/userApiKey/remark`、`POST /api/userApiKey/disable`、`POST /api/userApiKey/enable` 验证 `@Cacheable` / `@CacheEvict` 均不再报 `Cannot find cache named 'userApiKey'`。
