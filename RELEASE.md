# Switch Parental Controls · V6 DNS Edition

## 简体中文

这是基于 [gmaitxqqq 的原版 V6](https://github.com/gmaitxqqq/switch-pctltcp-remoteandlocal/tree/c33f1b7c0c40de930d7731a3f40ff8827f9e42c2) 的非官方修改版。感谢原作者提供 Switch 家长控制、双通道心跳和网页管理功能。

- **域名连接**　Switch 支持 IPv4、域名和 DDNS。远程和本地通道可以混用域名与 IP，一个服务只需配置一个地址。
- **网页登录**　管理员通过密码登录，可主动退出。取消局域网免登录和 URL 密钥，设备继续通过独立的 Bearer 凭据上报心跳。
- **NAS 部署**　单容器提供网页和 API，默认端口为 `18888`。改用非 root 用户和只读根文件系统，移除额外权限，并修正健康检查。
- **数据恢复**　修复容器重启后待执行命令恢复问题，兼容部分日期配额为空的心跳。

**升级前请备份模块、配置和 SQLite 命名卷。** 默认保留原版每周一北京时间 01:00 将七天额度全部设为每天 1 分钟的行为。需要固定周计划时请关闭自动回收。HTTP 为明文传输，请在可信网络使用。

详细安装说明和项目致谢见仓库中的 `README.md`。

## English

An unofficial modification of [gmaitxqqq's original V6](https://github.com/gmaitxqqq/switch-pctltcp-remoteandlocal/tree/c33f1b7c0c40de930d7731a3f40ff8827f9e42c2). Thanks to the original author for the Switch parental controls, dual heartbeat channels and web dashboard.

- **DNS support.** The Switch accepts IPv4 addresses, hostnames and DDNS names on either channel. A single service needs only one address.
- **Dashboard login.** Adds password login and logout. Removes the LAN login exemption and URL keys. The console continues to use a separate Bearer credential.
- **NAS deployment.** One container serves the dashboard and API on host port `18888` by default. It runs as a non-root user with a read-only root filesystem, drops extra privileges and includes a working health check.
- **Data recovery.** Fixes pending command recovery after a container restart and accepts heartbeats with missing limits for individual weekdays.

**Back up the module, configuration and SQLite volume before upgrading.** The inherited Monday reset sets all seven days to one minute each at 01:00 Beijing time (UTC+8). Disable automatic resets to retain a fixed weekly plan. This build uses plain HTTP. Prefer a trusted network.

See `README.en.md` in the repository for setup instructions and credits.
