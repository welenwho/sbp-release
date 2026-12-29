# SBP 安装与发行

此仓库只分发 SBP 的安装入口、编译后的安装包和版本说明。源代码在独立的私有仓库维护。

在 Linux 服务器的终端执行：

```bash
sh -c 'set -e; f=$(mktemp); trap "rm -f -- \"\$f\"" 0; curl -fLSs --proto "=https" --proto-redir "=https" --connect-timeout 15 --max-time 90 https://raw.githubusercontent.com/welenwho/sbp-release/main/install.sh -o "$f"; if [ "$(tail -n 1 "$f")" != "# SBP bootstrap complete" ] || ! bash -n "$f"; then echo "SBP bootstrap download is incomplete or invalid" >&2; exit 1; fi; bash "$f" "$@"' sbp-install
```

引导默认下载并校验最新稳定版。指定旧版时，在命令末尾追加 `--release-version 2.4.6`（替换为目标版本）。

- 新机器默认使用 Docker 快速安装。输入面板域名后，安装器会核对反代和 TCP 80/443，显示本机解析到的 A/AAAA。请核对解析并从外网确认端口可达。默认安装到 `/root/docker/sbp`，使用 Caddy、域名根路径和随机生成的管理员密码。
- Docker 首装中断后，排除故障并重跑同一命令即可继续。安装器沿用原版本、域名、凭据和已创建的数据卷。遇到归属不明的旧目录、容器或卷时，请先核实原部署及备份。
- 看到「面板 HTTPS 待就绪」时，用 `sbpctl doctor`、反代日志和异网访问检查证书、DNS 与网络。
- 菜单中的 Docker 高级安装支持自定义路径、Nginx 等选项。Native 继续使用宿主机 systemd 和 Nginx。
- 首次登录并更换初始密码后，在「运行概览 → 配置本机第一个节点」选推荐协议，预检端口并确认发布。若用另一台服务器，请选「添加远程节点」。发布后按页面提示放行对应 TCP 或 UDP 端口，导入自己的订阅，并从另一网络测试连接。
- 已有 SBP 自动识别部署模式和安装目录，显示版本并确认升级。
- 安装器保留现有订阅、凭据、数据库和代理核心；升级期间核心继续服务，脚本错误触发回滚。
- 安装不检测、不导入、不卸载 vasma；该流程由管理员在面板中手动发起。
- QNAP 本入口仅下载、校验并保留安装包，需使用包内专用 Container Station Compose 模板，不能使用通用 Docker 安装器覆盖。

支持 Linux amd64 / arm64。引导需要 Bash、curl、mktemp 和 tail；缺少 unzip 或校验工具时会提示安装。Docker 自动安装需要 systemd 和提供 Docker Engine、Compose v2 的 apt 或 dnf 软件源，也可预先安装它们。脚本从官方 GitHub 分发地址下载，不要求 GitHub Token。GitHub 不可达时可手动下载 ZIP 后运行包内 `install.sh`。

工作目录默认 `/var/tmp`，不会直接向小容量 `/tmp` 解压；空间不足时提示选择目录。QNAP 应选择 `/share` 下持久数据卷。

## 添加受管节点

在中心面板的“节点 → 添加节点”填写节点名称、公网主机名/IP，复制生成的一键命令到新 Linux 主机的 Bash 终端执行。无需事先下载 SBP 安装包；脚本会下载与中心一致的公开版本、校验、调用 Docker 节点安装器并等待注册成功。一次性 Token 不会放到下载 URL 或节点 `.env`。

目标机需要 Bash、curl，以及 root 或 sudo 权限。缺少 Docker/Compose 时由节点安装器安装。已有面板请使用接管流程；QNAP 继续使用专用运行结构。中心对应版本的安装包与镜像必须已公开发布。

## 手动下载

从 [Releases](https://github.com/welenwho/sbp-release/releases) 下载 ZIP 与同名 `.sha256` 文件，校验后解压执行 `install.sh`。每个版本附带维护文档，保留最近 20 个稳定版本。

## Docker 镜像

- `ghcr.io/welenwho/sbp:<版本>`
- `ghcr.io/welenwho/sbp-netctl:<版本>`
- `ghcr.io/welenwho/sbp-updater:<版本>`

核心使用 [singbox-v2ray-api](https://github.com/welenwho/singbox-v2ray-api) 的独立版本；升级平台不自动升级核心。
