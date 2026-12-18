# 智足天眼（AI Football）Docker 部署指南

本文档对应同目录下的 `docker-compose.yml`，用于部署客户端镜像 `1040155/ai-football`。面向单机部署，采用**宿主机网络模式（host）**。

---

## 一、前置条件

| 依赖             | 版本/要求                | 说明                               |
| -------------- | -------------------- | -------------------------------- |
| Docker         | 20.10+               | 需安装 Docker Engine                |
| Docker Compose | v2（`docker compose`） | 旧版 `docker-compose` v1 也可，命令相应替换 |
| MySQL          | 5.7 / 8.x            | 需**提前安装并建好数据库**，容器不自带数据库         |
| Redis          | 5+                   | 按配置运行在宿主机 `127.0.0.1:6379`       |
| 服务器            | 建议 2C4G 以上、磁盘 ≥ 20G  | 内置浏览器引擎开销较大，`shm_size` 固定 2GB    |

> 采用 `network_mode: host`，容器直接使用宿主机网络，因此 MySQL、Redis 都按 `127.0.0.1` 访问；**请确保宿主机的 3306、6379 已监听**，且 8000 端口未被占用。

---

## 二、快速部署

### 1. 准备目录

```bash
mkdir -p /opt/ai-football && cd /opt/ai-football
# 把 docker-compose.yml 放到该目录
```

容器会在同目录自动创建 `logs/`、`data/`、`runtime/` 三个目录，用于持久化日志、赛事数据和运行时文件，无需手动创建。

### 2. 创建 MySQL 数据库

```bash
mysql -u root -p
```

```sql
CREATE DATABASE football DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'football'@'%' IDENTIFIED BY '换成强密码';
GRANT ALL PRIVILEGES ON football.* TO 'football'@'%';
FLUSH PRIVILEGES;
```

> 表结构由应用首次启动自动创建并兼容升级，无需手动建表。账号需有建表权限。

### 3. 修改 docker-compose.yml

部署前**必须修改以下占位符**，否则存在安全风险或无法连接数据库：

| 变量                | 原值                        | 改成                                                 |
| ----------------- | ------------------------- | -------------------------------------------------- |
| `DATABASE_URL`    | `你的数据库用户名:你的数据库密码@…/数据库名` | 实际 MySQL 账号、密码、库名                                  |
| `AUTH_SECRET_KEY` | `12345678`                | 随机强密钥（如 `openssl rand -hex 32` 生成），用于会话签名，**务必修改** |
| `ADMIN_PATH`      | `admin`                   | 自定义后台路径，降低被扫风险                                     |
| `VNC_PASSWORD`    | `123456`                  | 远程桌面密码，**务必修改**                                    |

示例：

```yaml
- DATABASE_URL=mysql+pymysql://football:StrongPass@127.0.0.1:3306/football?charset=utf8mb4
- AUTH_SECRET_KEY=9f3c...（随机 32 字节以上）
- ADMIN_PATH=myadmin
- VNC_PASSWORD=AnotherStrongPass
```

### 4. 拉取镜像并启动

```bash
docker pull 1040155/ai-football
docker compose up -d
```

首次启动会拉起内置浏览器引擎（Xvfb + Chromium），约需 10~30 秒就绪。

### 5. 访问与初始化

- 主站：`http://服务器IP:8000`
- 管理后台：`http://服务器IP:8000/<你设置的 ADMIN_PATH>`

**第一个注册的账号自动成为管理员**，用该账号登录后台即可管理用户（激活/停用、重置密码）与查看任务状态。后续注册账号默认为未激活，需管理员在后台激活后才能使用。

远程桌面（500 反爬浏览器实时画面）已集成在后台管理页内，无需额外端口，密码即 `VNC_PASSWORD`。

---

## 三、配置项说明

| 环境变量                 | 默认值                      | 说明                                                              |
| -------------------- | ------------------------ | --------------------------------------------------------------- |
| `DATABASE_URL`       | （占位符，必改）                 | MySQL 连接串，格式 `mysql+pymysql://用户:密码@主机:3306/库名?charset=utf8mb4` |
| `TZ`                 | `Asia/Shanghai`          | 容器时区，影响赛程时间与定时任务                                                |
| `AUTH_SECRET_KEY`    | `12345678`（必改）           | 会话 Cookie 签名密钥，修改后已有登录态失效                                       |
| `ADMIN_PATH`         | `admin`                  | 后台管理入口路径                                                        |
| `REDIS_URL`          | `redis://127.0.0.1:6379` | Redis 地址（宿主机）                                                   |
| `ENABLE_500_BROWSER` | `1`                      | 内置浏览器引擎，用于过 500 彩票网人机验证；`1` 启用 / `0` 关闭                         |
| `VNC_PASSWORD`       | `123456`（必改）             | 远程桌面 VNC 密码                                                     |
| `CRAWLER_PORT`       | `8765`                   | 浏览器抓取引擎端口（仅监听 `127.0.0.1`，不对外）                                  |
| `CRAWLER_PROFILE`    | `/app/runtime/profile`   | 浏览器持久化配置目录，位于 `runtime` 卷内                                      |

其他关键设置：

- `network_mode: host`：容器共享宿主机网络，无需 `ports` 映射；端口冲突需注意。
- `shm_size: 2gb`：Chromium 共享内存，**不可删减**，否则浏览器引擎会反复假死。
- `ulimits.nofile: 65535`：文件描述符上限，**不可删减**，否则浏览器引擎 `Target.create` 失败。
- `restart: unless-stopped`：开机自启，异常退出自动拉起。

---

## 四、端口与持久化

### 端口

| 端口     | 服务        | 暴露范围                      |
| ------ | --------- | ------------------------- |
| `8000` | 主站 + 管理后台 | `0.0.0.0`（需在防火墙放行）        |
| `8765` | 浏览器抓取引擎   | `127.0.0.1`，仅容器内调用，公网不可达  |
| `5905` | VNC（RFB）  | `127.0.0.1`，经后台鉴权转发，不直接对外 |

### 数据卷

| 宿主机目录       | 容器内目录          | 内容                             |
| ----------- | -------------- | ------------------------------ |
| `./logs`    | `/app/logs`    | 运行日志、数据更新日志、浏览器引擎日志            |
| `./data`    | `/app/data`    | 赛事 JSON 数据、分析归档（**核心数据，重点备份**） |
| `./runtime` | `/app/runtime` | 浏览器 profile、VNC 密码、会话密钥等运行时文件  |

赛事数据以 `data/*.json` 为唯一主源，容器重建后数据仍保留。升级或迁移时备份这三个目录即可。

---

## 五、常用运维命令

```bash
# 查看状态
docker compose ps

# 查看日志（主服务 / 引擎）
docker compose logs -f app
docker logs -f football

# 重启 / 停止
docker compose restart app
docker compose down

# 升级镜像
docker compose pull
docker compose up -d

# 进入容器排查
docker exec -it football bash

# 检查浏览器引擎健康状态
docker exec football curl -s http://127.0.0.1:8765/health
```

数据备份示例：

```bash
tar czf ai-football-backup-$(date +%F).tar.gz /opt/ai-football/data /opt/ai-football/runtime
```

---

## 六、常见问题

| 现象                   | 排查方向                                                                                                    |
| -------------------- | ------------------------------------------------------------------------------------------------------- |
| 打不开 `http://IP:8000` | 确认容器在运行、8000 端口未被占用、防火墙/安全组已放行                                                                          |
| 后台登录报数据库错误           | 核对 `DATABASE_URL` 账号密码库名，确认 MySQL 在 `127.0.0.1:3306` 可连、账号有建表权限                                         |
| 500 阵容抓不到 / 远程桌面空白   | 确认 `ENABLE_500_BROWSER=1`，查 `logs/browser_crawler.log`、`logs/x11vnc.log`，并 `curl 127.0.0.1:8765/health` |
| 浏览器引擎反复假死            | 确认 `shm_size: 2gb` 与 `nofile: 65535` 未被删减                                                               |
| 修改密钥后所有账号掉登录         | 正常现象，`AUTH_SECRET_KEY` 变更会使旧会话失效，重新登录即可                                                                 |
| 注册账号无法使用             | 需管理员在后台激活该账号                                                                                            |



---

## 七、安全建议

1. 上线前务必修改 `AUTH_SECRET_KEY`、`ADMIN_PATH`、`VNC_PASSWORD` 三处默认值。
2. 生产环境建议前置 Nginx + HTTPS，并不要让 8000 端口裸奔公网。
3. MySQL、Redis 使用强密码，仅监听必要的网卡。
4. 定期备份 `data/` 与 `runtime/` 目录。

---

## 八、反馈与建议

欢迎反馈使用问题、Bug 或功能建议。请通过 GitHub Issues 提交，便于跟踪与回复：

- **提交地址**：https://github.com/e5sub/football-oracle/issues
- **提交前**：请先搜索已有 Issue，避免重复；同类问题可在已有 Issue 下补充。

### Bug 反馈请尽量包含

1. **问题描述**：一句话说明发生了什么、期望结果是什么。
2. **复现步骤**：如何操作能稳定复现（如访问某页面、执行某命令）。
3. **环境信息**：服务器系统 / 内核版本、Docker 与 Docker Compose 版本、机器配置。
4. **相关日志**：附上 `logs/` 下的报错片段（如 `data_update.log`、`browser_crawler.log`、`x11vnc.log`），可用 `docker logs football --tail 200` 获取。
5. **截图**：界面异常请附截图，注意打码账号、邮箱、激活码等敏感信息。

### 功能建议请说明

- 想解决的实际问题或使用场景；
- 期望的功能形态；
- 若有多套方案，欢迎一并列出优劣。

### 隐私提醒

提交 Issue 时**请勿粘贴** `AUTH_SECRET_KEY`、`VNC_PASSWORD`、数据库账号密码、激活码、Token、Cookie 等敏感信息，也不要公开服务器完整域名/IP 与后台路径。必要时请先脱敏。

> 紧急或涉及账号、授权、付费的问题，建议优先通过私有渠道联系维护者，不要在公开 Issue 中透露账户信息。
