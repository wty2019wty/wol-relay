# Wake-on-LAN 中继

forked from [danroc/wol-relay](https://github.com/danroc/wol-relay)

[English](README.md) | 简体中文

在多个网络或网卡之间中继网络唤醒（Wake-on-LAN，WOL）数据包。适用于目标设备位于
不同子网、需要跨网段远程唤醒的场景。

## 功能特性

- 在指定的网卡（或网段）上监听 WOL 数据包
- 将合法的 WOL 数据包转发到其他所有受监控的网络
- 跳过数据包来源网络，并对重叠的广播目标去重，避免转发环路和重复广播
- 转发时保留可选的 SecureOn 密码（4 或 6 字节尾部）
- 轻量、易于部署（单个二进制文件或 Docker 镜像）
- 支持 Linux 和 Windows（x86_64 与 ARM64）
- 提供多架构容器镜像（linux/amd64 与 linux/arm64）
- 目标网络既可用网卡名指定，也可用 CIDR 表示法指定

## 使用方法

### Docker Compose

将以下服务加入你的 `compose.yaml`，即可在 `eno1` 和 `eno2` 两块网卡之间中继
WOL 数据包：

```yaml
services:
  wol-relay:
    image: ghcr.io/wty2019wty/wol-relay:latest
    container_name: wol-relay
    network_mode: host
    command: eno1 eno2
    security_opt:
      - no-new-privileges:true
    restart: unless-stopped
```

> **注意：** 必须使用 `network_mode: host`，容器才能访问宿主机的网卡和广播包。

已发布的镜像标签：

| 标签 | 来源 |
| --- | --- |
| `latest` | 最新的 `v*` 发布标签 |
| `edge` | `main` 分支的最新构建 |
| `develop` | `dev` 分支的最新构建 |
| `0.2.12`、`0.2`、`0` | 发布标签 |

容器监听 UDP 9 端口，属于特权端口，因此镜像默认以 root 运行。如需以非 root
用户运行，请授予 `CAP_NET_BIND_SERVICE` 权限并显式指定用户。

### 独立运行

每个 [GitHub 发布页](https://github.com/wty2019wty/wol-relay/releases)都提供
Linux 和 Windows（x86_64 与 ARM64）的预编译二进制文件。你也可以直接在宿主机上
构建并运行：

```sh
# 构建二进制文件
cargo build --release

# 运行中继程序
sudo ./target/release/wol-relay eno1 eno2
```

将 `eno1` 和 `eno2` 替换为你实际的网卡名称。Windows 上请使用 `netsh interface`
显示的接口别名（例如 `"Ethernet 2"`），匹配时不区分大小写。发送广播包可能需要
管理员权限。

### 命令行参数

中继程序既可以通过命令行参数配置，也可以通过环境变量配置（命令行参数优先）：

| 参数 / 选项          | 环境变量               | 默认值  | 说明                                                                    |
| -------------------- | ---------------------- | ------- | ----------------------------------------------------------------------- |
| `<TARGETS>...`       | `WOL_RELAY_TARGETS`    |         | 必填。参与中继的网络或网卡，可指定网卡名或 CIDR 表示法（通过环境变量设置时以逗号分隔） |
| `-l`、`--log-level`  | `WOL_RELAY_LOG_LEVEL`  | `info`  | 日志级别：`debug`、`info`、`warn`、`error`                              |
| `-F`、`--log-format` | `WOL_RELAY_LOG_FORMAT` | `auto`  | 日志格式：`auto`（终端输出文本，否则输出 JSON）、`json`、`text`         |
| `-h`、`--help`       |                        |         | 打印帮助信息并退出                                                      |
| `-V`、`--version`    |                        |         | 打印版本号并退出                                                        |

目标网络也可以通过 `WOL_RELAY_TARGETS` 设置（逗号分隔），例如在 Docker Compose 中：

```yaml
services:
  wol-relay:
    image: ghcr.io/wty2019wty/wol-relay:latest
    network_mode: host
    environment:
      WOL_RELAY_TARGETS: eno1,eno2
```

日志写入 stdout，有两种格式。文本格式（`auto` 在终端下的默认输出）为
`[时间 级别] 消息 key=value ...`；JSON 格式（stdout 不是终端时使用）每行一个
JSON 对象，包含 `time`、`level`、`message` 字段以及事件字段（如 `source_ip`、
`target_network`、`target_mac`、`packet_size`）。`RUST_LOG` 可覆盖已配置的日志
级别。

### CIDR 目标

也可以直接用 CIDR 表示法指定网络，包括用 /32 单播中继到某台主机：

```sh
# 在网卡 eno1 与某个远程子网之间中继
sudo ./wol-relay eno1 10.0.0.0/24

# 单播中继到指定主机
sudo ./wol-relay eno1 192.168.2.5/32

# 混合使用网卡名与 CIDR
sudo ./wol-relay eno1 eno2 10.0.0.0/24 172.16.0.10/32
```

## 限制

- 仅支持 IPv4 和 UDP 9 端口。
- 仅转发标准魔术包：6 字节的 `FF` 帧头 + 重复 16 次的目标 MAC（共 102 字节），
  可选地附带 4 或 6 字节的 SecureOn 密码。其他格式的数据包会被丢弃，并以解析
  失败记入日志。
- 出于防转发环路的考虑，中继主机自身发出的数据包会被忽略。因此，同一台主机上
  运行的 WOL 发送程序不会被本进程转发。
- 多台中继器连成环形拓扑时仍可能产生环路；请避免环形的中继拓扑。
- 重叠的目标网络会被折叠进更大的网络。请避免不同网卡上出现重叠子网，因为它们
  可能代表彼此隔离的广播域。
- Wake-on-LAN 没有任何认证机制。任何能在受监控网络上发包的人都可以触发转发的
  唤醒包。
- 网卡名在 Unix 上区分大小写，在 Windows 上不区分大小写。

## 运行要求

- Linux 或 Windows（x86_64 与 ARM64）
- Rust 1.88+（从源码构建时）
- 足够的权限以访问网卡并发送广播包

## 开发

- 运行测试：

  ```sh
  cargo test
  ```

- 构建 Docker 镜像：

  ```sh
  docker build -t wol-relay .
  ```

## Proxmox OCI 入口点

```sh
/bin/sh -c "sleep 5 && exec /usr/local/bin/wol-relay eth0 eth1"
```
