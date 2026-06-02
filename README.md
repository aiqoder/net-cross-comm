# Chirp 内网穿透（公开发布）

本仓库为 **Chirp 商用版** 的公开发布渠道，仅托管各版本构建产物与安装脚本，**不包含源码**。  
请在 [Releases](https://github.com/aiqoder/net-cross-comm/releases) 页面下载对应平台的安装包。

## 系统要求

| 组件 | 要求 |
|------|------|
| 服务端 / 客户端（脚本安装） | Linux，`amd64` 或 `arm64`，需 `root`、`systemd`、`curl` |
| 桌面端 | 见 Release 中 macOS / Windows / Linux 安装包 |

默认端口（可在安装目录下的 `.env` 中修改）：

| 端口 | 用途 |
|------|------|
| `15001` | 穿透 gRPC（客户端连接服务端） |
| `8080` | Web 管理界面 / HTTP API（若被占用会自动递增） |

---

## 部署指南

### 方式一：一键安装（推荐）

每个 Release 均附带 `install.sh`，可直接通过 GitHub 加速代理执行，无需克隆仓库。  
**默认安装 latest 最新版**；也可在命令末尾加 `-v v2.0.1` 指定版本。

国内网络建议使用 **`https://gh-proxy.com`** 作为 `GHPROXY`（仅加速 `github.com` 资源下载）。  
`GHPROXY` **不要**用于 `api.github.com`；安装脚本会通过 `releases/latest` 重定向解析版本，无需 API 代理。

#### 安装服务端

```bash
curl -fsSL \
  https://gh-proxy.com/https://github.com/aiqoder/net-cross-comm/releases/latest/download/install.sh \
  | sudo GHPROXY=https://gh-proxy.com bash -s -- server
```

安装完成后：

- 二进制：`/usr/local/bin/chirp`
- 数据目录：`/var/lib/chirp`
- systemd 服务名：`chirp`

首次启动会在 `/var/lib/chirp/.env` **自动生成** `CHIRP_KEY`（用于服务端激活与客户端认证，请妥善保存）：

```bash
sudo journalctl -u chirp -n 80 | grep CHIRP_KEY
# 或直接查看
sudo cat /var/lib/chirp/.env
```

#### 安装客户端

将 `SERVER_IP` 与 `YOUR_KEY` 替换为服务端地址及与服务端一致的密钥：

```bash
curl -fsSL \
  https://gh-proxy.com/https://github.com/aiqoder/net-cross-comm/releases/latest/download/install.sh \
  | sudo GHPROXY=https://gh-proxy.com bash -s -- client \
      -s SERVER_IP:15001 \
      -k YOUR_KEY
```

安装完成后：

- 二进制：`/usr/local/bin/chirp-client`
- 配置：`/var/lib/chirp-client/.env`
- systemd 服务名：`chirp-client`

#### 安装参数说明

| 参数 / 环境变量 | 说明 |
|----------------|------|
| `-v, --version` | Release tag，如 `v2.0.1`（默认 `latest` 安装最新版） |
| `-p, --proxy` | GitHub 加速前缀，如 `https://gh-proxy.com` |
| `GHPROXY` | 同上，用于加速下载二进制、脚本包及 GitHub API |
| `-s, --server` | 客户端：服务端地址，如 `1.2.3.4:15001` |
| `-k, --key` | 客户端：认证密钥（须与服务端 `CHIRP_KEY` 一致） |

国内网络建议全程使用同一代理前缀，例如：

```bash
export GHPROXY=https://gh-proxy.com
curl -fsSL "${GHPROXY}/https://github.com/aiqoder/net-cross-comm/releases/latest/download/install.sh" \
  | sudo -E bash -s -- server
```

若代理不可用，可显式指定版本（跳过 GitHub API 解析）：

```bash
curl -fsSL \
  https://gh-proxy.com/https://github.com/aiqoder/net-cross-comm/releases/download/v2.0.2/install.sh \
  | sudo bash -s -- server -v v2.0.2 -p https://gh-proxy.com
```

### 方式二：手动下载二进制

在 [Releases](https://github.com/aiqoder/net-cross-comm/releases) 下载对应文件后自行部署：

| 文件 | 说明 |
|------|------|
| `server-linux-amd64` / `server-linux-arm64` | 服务端 |
| `client-linux-amd64` / `client-linux-arm64` | 客户端 |
| `chirp-commercial-*-macos.dmg` | macOS 桌面端 |
| `chirp-commercial-*-windows-amd64.exe` | Windows 桌面端 |
| `chirp-commercial-*-linux-amd64` | Linux 桌面端 |

示例（amd64 服务端）：

```bash
chmod +x server-linux-amd64
sudo mv server-linux-amd64 /usr/local/bin/chirp
# 在运行目录准备 .env（CHIRP_KEY 等），然后以前台或自建 systemd 方式启动
```

### 方式三：桌面端

从 Release 下载对应平台的桌面安装包，按图形界面向导配置服务端地址与密钥即可。

---

## 使用方法

### 服务管理（systemd）

**服务端：**

```bash
sudo systemctl start chirp      # 启动
sudo systemctl stop chirp       # 停止
sudo systemctl restart chirp    # 重启
sudo systemctl status chirp     # 状态
sudo journalctl -u chirp -f     # 日志
```

**客户端：**

```bash
sudo systemctl start chirp-client
sudo systemctl stop chirp-client
sudo systemctl restart chirp-client
sudo systemctl status chirp-client
sudo journalctl -u chirp-client -f
```

### Web 管理界面

1. 服务端安装并启动后，在日志或 `/var/lib/chirp/.env` 中确认 `CHIRP_HTTP_PORT`（默认 `8080`）。
2. 浏览器访问：`http://<服务端IP>:<HTTP端口>`（本机可用 `http://127.0.0.1:8080`）。
3. 在界面中配置隧道、端口映射等（客户端需已用相同 `CHIRP_KEY` 连接服务端）。

客户端本机 Web（若启用）：默认 `http://127.0.0.1:8080`，以实际 `.env` 中 `CHIRP_WEB_PORT` 为准。

### 环境变量参考

配置文件路径（脚本安装）：`/var/lib/chirp/.env`、`/var/lib/chirp-client/.env`

| 变量 | 服务端 | 客户端 | 说明 |
|------|:------:|:------:|------|
| `CHIRP_KEY` | ✓ | ✓ | 认证密钥，两端必须一致 |
| `CHIRP_SERVER_ADDR` | | ✓ | 服务端地址，如 `1.2.3.4:15001` |
| `CHIRP_SERVER_PORT` | ✓ | | gRPC 端口（默认 `15001`） |
| `CHIRP_HTTP_PORT` | ✓ | | 服务端 Web/API 端口 |
| `CHIRP_WEB_PORT` | | ✓ | 客户端 Web 端口 |
| `CHIRP_DATA_DIR` | ✓ | ✓ | 数据目录 |

修改配置后请重启对应服务：

```bash
sudo systemctl restart chirp          # 服务端
sudo systemctl restart chirp-client   # 客户端
```

### 卸载

从 Release 下载 `chirp-install.tar.gz` 解压后，其中包含 `chirp-uninstall.sh`；或手动停止服务并删除文件：

```bash
sudo systemctl stop chirp chirp-client
sudo systemctl disable chirp chirp-client
sudo rm -f /etc/systemd/system/chirp.service /etc/systemd/system/chirp-client.service
sudo rm -f /usr/local/bin/chirp /usr/local/bin/chirp-client
sudo systemctl daemon-reload
# 可选：删除数据 sudo rm -rf /var/lib/chirp /var/lib/chirp-client
```

---

## Release 产物一览

| 产物 | 文件名示例 |
|------|------------|
| 安装入口 | `install.sh` |
| 安装脚本包 | `chirp-install.tar.gz` |
| 服务端 | `server-linux-amd64` |
| 客户端 | `client-linux-amd64` |
| 桌面 macOS | `chirp-commercial-2.0.0-macos.dmg` |
| 桌面 Windows | `chirp-commercial-2.0.0-windows-amd64.exe` |
| 桌面 Linux | `chirp-commercial-2.0.0-linux-amd64` |

---

## 常见问题

**Q: 下载很慢或超时？**  
A: 设置 `GHPROXY=https://gh-proxy.com` 后重试（curl 入口与安装脚本内下载需使用同一前缀）。备选：`https://gh-proxy.org`。若仍失败，改用 `-v v2.0.2` 指定版本，或从 Releases 手动下载二进制后用 `-l` 本地安装。

**Q: 客户端连不上服务端？**  
A: 确认防火墙已放行 gRPC 端口（默认 `15001`），且客户端 `CHIRP_KEY` 与服务端 `.env` 中一致。

**Q: 如何查看自动生成的密钥？**  
A: `sudo cat /var/lib/chirp/.env` 或 `sudo journalctl -u chirp -n 100`。

---

## 说明

- 源码在私有仓库维护，问题反馈请通过购买渠道或商务支持联系。
- 版本更新请关注本仓库 [Releases](https://github.com/aiqoder/net-cross-comm/releases)。
