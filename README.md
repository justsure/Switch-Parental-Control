# Switch 家长控制 · V6 DNS 版

简体中文 · [English](README.en.md) · [更新说明](RELEASE.md)

用手机或电脑浏览器查看 Switch 今天玩了多久、还剩多少时间，临时加减分钟，或设置一周七天的限额。一个 Docker 容器同时提供管理网页和心跳接口，数据保存在 SQLite 中。

Switch 会主动向服务器发送心跳，并从响应中领取命令。更换 Wi-Fi 后，只要新网络可以访问服务器，就能继续接收指令。无需给 Switch 分配固定 IP 或开放入站端口。

> **使用前请注意**　当前版本使用明文 HTTP。能观察或修改链路流量的人可能获取设备密钥、管理员密码和会话 Cookie，或篡改指令。优先在可信网络使用。请为本服务设置独立密码，避免公开 NAS 管理端口。

## 项目来源与致谢

本项目是基于 **[gmaitxqqq / switch-pctltcp-remoteandlocal](https://github.com/gmaitxqqq/switch-pctltcp-remoteandlocal)** 的非官方修改版，代码基线为 [V6 提交 `c33f1b7`](https://github.com/gmaitxqqq/switch-pctltcp-remoteandlocal/commit/c33f1b7c0c40de930d7731a3f40ff8827f9e42c2)。感谢原作者实现 Switch 家长控制、双通道心跳、网页管理、命令队列与回执、SQLite 持久化和每周回收。

| 来源 | 与本项目的关系 |
| --- | --- |
| [switch-pctltcp-web · V3](https://github.com/gmaitxqqq/switch-pctltcp-web) | 上游注明的局域网网页管理基础 |
| [switch-pctltcp-sysmodule · V4](https://github.com/gmaitxqqq/switch-pctltcp-sysmodule) | 同系列的后台模块与开机自启版本 |
| [switch-pctltcp-remote · V5](https://github.com/gmaitxqqq/switch-pctltcp-remote) | 同系列的远程心跳版本 |
| [SysDVR](https://github.com/exelix11/SysDVR) · [sys-con](https://github.com/o0Zz/sys-con) | V6 原作者分别列为 CI 构建、Makefile 与 NPDM 打包参考 |

上述早期版本和构建参考项目无需另行安装。Switch 端使用 [devkitPro](https://devkitpro.org/) 和 [libnx](https://github.com/switchbrew/libnx) 编译。服务端沿用 [FastAPI](https://github.com/fastapi/fastapi)、[Uvicorn](https://github.com/Kludex/uvicorn)、[APScheduler](https://github.com/agronholm/apscheduler) 和 [aiosqlite](https://github.com/omnilib/aiosqlite)，版本见 [requirements.txt](server/requirements.txt)。

## 相对原版 V6 的修改

| 部分 | 本版改动 |
| --- | --- |
| [Switch 网络客户端](source/heartbeat_client.c) | 将 `inet_addr` 改为 `getaddrinfo`，支持 IPv4 地址、域名和 DDNS，依次尝试解析出的 IPv4 地址。心跳仅用 Bearer 请求头传递密钥，移除了 URL 中的密钥。 |
| [管理网页与 API](server/app.py) | 新增密码登录和退出，网页使用 12 小时的 HttpOnly、SameSite=Strict 会话 Cookie。取消局域网免登录和 URL 密钥认证，管理员 API 仍接受独立的 Bearer 凭据。 |
| [Docker 部署](server/docker-compose.yml) | 将凭据移到 `.env`，默认映射 `18888 → 8888`。改用非 root 用户、只读根文件系统，移除额外容器权限，限制为 1 个 CPU 核心和 256 MiB 内存。使用 Python 进行健康检查。 |
| [数据恢复](server/db.py) | 修正 SQLite 行读取、回执时间字段和恢复后的命令对象转换。心跳允许一周中部分日期的配额为 `null`。 |

沿用原版 [家长控制逻辑](source/pctl_handler.c)、[主循环](source/main.c)、双通道和周一重置策略。网页显示每日用时与命令记录，暂不提供按游戏划分的时间线、可玩时段或单次连续游玩上限。管理网页目前使用中文。

## 1. 启动 NAS 服务

准备 Docker 和 Docker Compose。首次从源码安装时，在仓库根目录执行以下命令。升级已有服务时请保留原来的 `.env`。

```sh
cd server
cp .env.example .env
```

编辑 `.env`，将示例值换成两串不同的随机密码。建议各用 32 位随机英文字母和数字。程序接受 16–128 个可打印 ASCII 字符，首尾不能有空格。

| 配置 | 用途 |
| --- | --- |
| `PSK_SWITCH` | 设备密钥，必须与 Switch 的 `psk` 一致 |
| `PSK_ADMIN` | 管理网页密码，只保存在服务器端 |
| `SERVER_PORT` | NAS 主机端口，默认 `18888` |
| `WEEKLY_RESET_ENABLED` | 是否自动回收时间，默认 `true` |
| `WEEKLY_RESET_CRON` | 默认 `0 1 * * mon`，北京时间每周一 01:00 |
| `WEEKLY_RESET_MINUTES` | 重置后每天的限额，默认 `1` 分钟 |

在包含 `docker-compose.yml` 的目录中，选择一种方式准备镜像。

- **源码构建**　运行 `docker compose build`。
- **离线安装**　如已另行取得 x86-64 镜像，运行 `docker load -i switch-pctl-v6-dns-amd64.tar`。ARM64 用户请从源码构建。

然后启动服务。

```sh
docker compose up -d --no-build
docker compose ps
```

打开 `http://<NAS地址>:18888/`，输入 `PSK_ADMIN` 登录。`/health` 返回 `{"status":"ok"}` 表示数据库及启用的调度器可用。Switch 是否在线请查看网页上的“最近心跳”。

## 2. 安装 Switch 模块

需要已配置好 Atmosphère 的 Switch。操作 SD 卡前请关机，备份已有的 BD23 模块及配置，并停用可能同时写入时间限额的旧模块。

1. 使用本修改版编译的模块，或在配置好 devkitA64 和 libnx 的环境中，回到仓库根目录执行 `make -j2`。将生成的 `pctltcp-sysmodule.nsp` 复制为下图所示的 `exefs.nsp`，无需用游戏安装器安装。
2. 如果使用本仓库 CI 生成的压缩包，将其中的 `atmosphere` 合并到 SD 卡根目录。手动打包时，另复制 [toolbox.json](toolbox.json) 并创建空文件 `flags/boot2.flag`。
3. 将 [tunnel.conf.example](tunnel.conf.example) 复制为 `tunnel.conf`，以 UTF-8 纯文本保存。请核对 SD 卡上的四个路径。

```text
atmosphere/contents/010000000000BD23/exefs.nsp
atmosphere/contents/010000000000BD23/toolbox.json
atmosphere/contents/010000000000BD23/flags/boot2.flag
switch/pctltcp-sysmodule/tunnel.conf
```

下面以单服务器为例。

```json
{
  "host": "switch.example.com",
  "port": 18888,
  "psk": "replace-with-your-device-key"
}
```

`host` 只填 IPv4 地址或能解析到 IPv4 的域名，不带协议、端口或路径。`port` 填 Switch 实际访问的端口。将 `psk` 替换为服务端的 `PSK_SWITCH`，请勿写入管理员密码。

启动 emuMMC 并联网。网页显示最近心跳后，可试加 5 分钟，等待“已确认”并核对主机上的实际额度。离线时命令会排队，避免重复点击。

### 可选的第二台服务器

在同一个 JSON 对象中追加 `local_host`、`local_port` 和 `local_psk` 三个字段，即可启用第二个通道。地址可以混用域名和 IPv4。两个通道同时运行，均可下发命令。两台独立服务器建议仅让其中一台执行周一重置。

外出时，陌生 Wi-Fi 可能有相同的内网地址，明文密钥可能被发往错误设备。只运行一个服务时，推荐使用一个在家中和外部均可达的域名。

### 外网访问

域名需要有可用的 IPv4 解析，动态公网地址可配合 DDNS。检查服务器的 TCP 端口、路由器转发和防火墙。运营商 CGNAT 可能使普通端口转发失效。家中通过公网域名访问可能需要 NAT 回环或内网 DNS。不要把 NAS 管理后台暴露到公网。

## 3. 日常管理与故障排查

**每周回收**　临时加时会改变对应星期的配额。例如本周三调到 90 分钟，下周三可能沿用这一额度。默认周一 01:00，服务器把七天都设为 1 分钟的命令加入队列。这也会覆盖手动设置的整周计划。需要保留固定周计划时，可将 `WEEKLY_RESET_ENABLED` 设为 `false`。Switch 离线时要等重新连接，服务器错过调度时间则需手动核对和回收。

**修改密码**　在原 Compose 项目目录编辑 `.env` 后执行以下命令。普通重启不会更新环境变量。仅修改 `PSK_ADMIN` 时，网页需重新登录，Switch 无需改动。更换 `PSK_SWITCH` 时同步更新 SD 卡配置并重启主机。

```sh
docker compose up -d --force-recreate --no-build
```

| 现象 | 检查方法 |
| --- | --- |
| 网页能打开，心跳显示 `--` | 确认自启标记和配置路径，检查 SD 卡 `switch/pctltcp-sysmodule/sysmodule.log`。服务超过 90 秒未收到有效心跳会显示离线，连续失败时重试间隔最长 5 分钟。 |
| `POST /heartbeat` 返回 401 | 核对设备密钥和容器配置。不要把真实密钥贴到 Issue。 |
| 登录提示密码错误 | `POST /login` 返回 401 时检查密码。相同 IP 在 5 分钟内失败 5 次后，后续请求会收到 429，请等待当前窗口结束。 |
| 重新部署后找不到旧数据 | 检查 Compose 项目名和命名卷。SQLite 位于 `pctl-data` 卷中的 `/data/pctl_commands.db`。复用旧卷时确认 UID/GID `10001:10001` 可以写入。 |

请备份命名卷，避免运行会删除卷的 `docker compose down -v`。不要提交 `.env`、`tunnel.conf`、数据库或未脱敏的日志。

## 验证范围

已通过 devkitPro 编译并检查 BD23 的 NSP 结构。在 Linux/amd64 的隔离 Docker 环境中，用模拟设备验证了登录、心跳、命令回执、重启恢复、周一调度时间和重置指令。ARM64 构建、不同固件、跨网络重连及长期运行仍需在目标环境验证。
