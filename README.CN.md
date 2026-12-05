# Web Serial Monitor

![Web Serial Monitor](assets/images/SerialMonitor.png)

一个轻量级 Web 串口监视器，用于远程硬件调试和团队协作。

[English documentation](README.md)

## 项目简介

在连接串口设备的电脑上运行服务，其他用户即可通过浏览器访问。浏览器与 Flask-SocketIO 通信，服务端通过 `pyserial-asyncio` 桥接物理串口。浏览器客户端无需安装本地串口驱动，也不依赖浏览器的 Web Serial API。

多个客户端可以共享同一个串口，但波特率、数据位、校验位和停止位必须一致。第一个客户端连接时打开物理串口，最后一个客户端断开后关闭串口。

## 功能特性

- 实时串口收发，支持多个客户端同时监视同一设备。
- 动态刷新串口列表，支持预设或自定义波特率；浏览器可选择 5–8 数据位、无/偶/奇校验以及 1/1.5/2 停止位。
- UTF-8 文本或原始 HEX 显示；文本发送可选择 CRLF、LF、CR 或无结束符，HEX 发送支持 `FF 01 AB CD` 等输入，不追加结束符。
- 定时发送，间隔最小为 100 ms。
- 可选时间戳、RX/TX 指示灯、彩色日志、清空日志及下载当前显示的日志。
- 浏览器最多保留 5,000 条日志，限制显示区的内存增长。
- 提供文本设备模拟器、HipNuc HI91 IMU 模拟器和无界面 Python Socket.IO 客户端。

文本接收模式将 CRLF 和 CR 统一为 LF，移除 ANSI CSI 转义序列，并按完整行显示。未结束的行会缓存到收到换行或串口连接关闭时再输出。二进制数据或没有换行的数据建议使用 HEX 显示；HEX 日志对应收到的字节块，不代表协议帧边界。

## 技术栈

| 组件 | 实现 |
| --- | --- |
| 后端 | Python、Flask、Flask-SocketIO、pyserial、pyserial-asyncio |
| 前端 | Jinja2、HTML、CSS、原生 JavaScript |
| 实时通信 | Socket.IO，使用 `/serial` 命名空间 |
| 并发模型 | Flask-SocketIO threading 模式，每个串口后台线程运行独立的 asyncio 事件循环 |
| 测试 | pytest、pytest-asyncio |

项目不使用 eventlet/gevent monkey-patching。浏览器目前从 CDN 加载 Socket.IO 4.7.5，因此需要能够访问该 CDN。

## 安装与运行

准备带有 `pip` 的 Python 3 环境，并确保运行服务的电脑具有目标串口的访问权限。

```sh
git clone https://github.com/fyx2490451297/WebSerialMonitor.git
cd WebSerialMonitor
```

创建并激活虚拟环境：

**Windows PowerShell**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Linux/macOS**

```sh
python3 -m venv .venv
source .venv/bin/activate
```

在仓库根目录安装依赖并启动服务：

```sh
python -m pip install -r requirements.txt
python run.py
```

本机访问 `http://localhost:50002`，其他电脑访问 `http://<服务器地址>:50002`。默认监听 `0.0.0.0:50002`，可在 `config.py` 中修改 `HOST` 和 `PORT`。防火墙仅应向预期客户端开放对应的 TCP 端口。

可通过环境变量设置 `SECRET_KEY`；未设置时，应用会在启动时生成随机密钥。该密钥并不提供用户身份认证。

## 浏览器使用指南

1. 选择串口及通信参数。设备插入后可点击 **Refresh** 刷新列表。
2. 点击 **Open Port** 打开串口。连接期间通信参数被锁定；其他客户端必须使用相同参数才能加入该串口。
3. 查看接收文本，或启用 **HEX Display** 查看原始字节。切换模式仅影响后续日志，不转换已有内容。
4. 输入消息后按回车或点击 **Send**。文本模式可选择结束符，发送区域的 **HEX** 选项用于发送二进制数据。
5. 需要重复发送时，设置毫秒间隔并启用 **Timed Send**；取消勾选即可停止，连接断开时也会停止定时发送。
6. 连接期间可点击 **Save Log** 下载显示区日志，或使用 **Clear Log** 清空日志；点击 **Close Port** 断开连接。

日志不是服务端持久化采集记录，超过显示上限的旧日志会被丢弃。TX 日志仅记录当前浏览器的发送请求，不代表设备确认，也不是所有客户端共享的发送历史。

## 无物理设备时的测试

模拟器脚本不会自动创建虚拟串口，需要先准备一对相互连接的虚拟串口：

- **Windows：** 使用 com0com 等工具创建一对端口，例如 `COM16` 和 `COM17`。
- **Linux/macOS：** 安装 `socat` 后运行以下命令，记录输出的两个 PTY 路径，并保持该进程运行。

```sh
socat -d -d pty,raw,echo=0 pty,raw,echo=0
```

Windows 下，在其中一个端口运行模拟器：

```powershell
# 周期发送文本传感器数据，并记录收到的命令
python tools\virtual_device.py COM16 --baudrate 115200

# 或者：以 100 Hz 发送 HipNuc HI91 二进制帧
python tools\imu_virtual_device.py COM16 --baudrate 115200 --rate 100
```

浏览器连接另一端（`COM17`），设置为 115200 波特率、8N1。使用 IMU 模拟器时启用 **HEX Display**。同一端口只能运行一个模拟器。Linux/macOS 下使用对应的 `tools/` 脚本路径，并将 COM 名称替换为 PTY 路径。

### 无界面客户端

Python 客户端连接的是服务端，而非直接打开本地串口；端口参数指定的是服务器上的串口：

```powershell
python tools\client.py COM17 --baudrate 115200
python tools\client.py COM17 --server http://192.168.1.10:50002 --hex
```

还支持 `--bytesize`、`--parity`（`N/E/O/M/S`）和 `--stopbits`（`1/1.5/2`），参数必须与该串口已有连接一致。此客户端用于监听和记录接收数据，不提供交互式发送功能。

## Linux systemd 部署

`webserialmonitor.service` 是包含特定机器路径和账户名的模板。安装前请根据实际环境修改 `User`、`Group`、`WorkingDirectory` 和 `ExecStart`，使其指向正确的项目目录及虚拟环境。服务账户还需要串口访问权限，Linux 下通常通过加入 `dialout` 组获得。

修改模板并在对应虚拟环境中安装依赖后执行：

```sh
sudo cp webserialmonitor.service /etc/systemd/system/webserialmonitor.service
sudo systemctl daemon-reload
sudo systemctl enable --now webserialmonitor.service
sudo systemctl status webserialmonitor.service
journalctl -u webserialmonitor.service -f
```

当前入口使用 Werkzeug，并设置了 `allow_unsafe_werkzeug=True`。应用没有内置身份认证或权限控制，默认使用 HTTP。不要直接暴露到公网；应限制在可信网络内，或通过支持 Socket.IO/WebSocket、带身份认证及 HTTPS 的反向代理提供访问。

## 开发与测试

```sh
python -m pip install -r requirements.txt -r requirements-dev.txt
python -m pytest
```

`pytest.ini` 将测试目录设为 `tests/`，并启用自动 asyncio 测试处理。现有测试覆盖配置、HTTP 路由、串口事件处理、串口管理及工具函数。

| 路径 | 用途 |
| --- | --- |
| `run.py`、`config.py` | 服务入口及监听配置 |
| `app/__init__.py` | Flask 工厂、页面路由及 `/api/list_ports` |
| `app/extensions.py` | 共享 Socket.IO 实例与串口连接状态 |
| `app/serial/handlers.py` | 连接生命周期及发送事件 |
| `app/serial/manager.py` | 异步串口传输、接收解码及发送队列 |
| `app/utils.py` | 串口枚举及辅助函数 |
| `app/templates/`、`app/static/` | 浏览器页面、样式及 JavaScript |
| `tools/` | 文本/IMU 模拟器与无界面客户端 |
| `tools/example/imu_reader.py` | HipNuc 帧解析及串口读取示例 |
| `tests/` | 自动化测试 |
| `webserialmonitor.service` | Linux 服务模板 |
