# Web Serial Monitor

![Web Serial Monitor](assets/images/SerialMonitor.png)

A lightweight web-based serial monitor for remote hardware debugging and team collaboration.

[中文文档](README.CN.md)

## Overview

Run the server on a computer connected to your serial device, then access it through a browser. The browser communicates with Flask-SocketIO; the server bridges messages to the physical serial port using `pyserial-asyncio`. Browser clients do not need local serial drivers or the Web Serial API.

Multiple clients can share one port, provided they use the same baud rate, data bits, parity, and stop bits. The first client opens the physical port; the last client disconnecting causes it to close.

## Features

- Real-time serial receive and send, with multiple clients sharing the same device.
- Refreshable port list, preset or custom baud rates, 5–8 data bits, None/Even/Odd parity, and 1/1.5/2 stop bits in the browser.
- UTF-8 text or raw HEX display; text sending with selectable CRLF/LF/CR/no line ending, or HEX sending such as `FF 01 AB CD` without an appended line ending.
- Timed sending with an interval of at least 100 ms.
- Optional timestamps, RX/TX indicators, color-coded logs, log clearing, and download of the currently displayed log.
- A 5,000-line display limit to bound browser log growth.
- Text-device and HipNuc HI91 IMU simulators, plus a headless Python Socket.IO client.

Text receive mode normalizes CRLF and CR to LF, removes ANSI CSI escape sequences, and displays complete lines. An unfinished line is buffered until a newline arrives or the serial connection closes. Use HEX display for binary data or data without line endings; HEX entries represent received byte chunks, not protocol frame boundaries.

## Tech stack

| Component | Implementation |
| --- | --- |
| Backend | Python, Flask, Flask-SocketIO, pyserial, pyserial-asyncio |
| Frontend | Jinja2, HTML, CSS, vanilla JavaScript |
| Real-time communication | Socket.IO on the `/serial` namespace |
| Concurrency | Flask-SocketIO threading mode, with an asyncio event loop in each serial background thread |
| Tests | pytest, pytest-asyncio |

The application does not use eventlet/gevent monkey-patching. The browser currently loads Socket.IO 4.7.5 from a CDN, so it needs access to that CDN.

## Installation and startup

Install Python 3 with `pip`, and ensure the server can access the target serial port.

```sh
git clone https://github.com/fyx2490451297/WebSerialMonitor.git
cd WebSerialMonitor
```

Create and activate a virtual environment:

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

Install dependencies and start the server from the repository root:

```sh
python -m pip install -r requirements.txt
python run.py
```

Open `http://localhost:50002` on the server, or `http://<server-address>:50002` from another computer. The default listener is `0.0.0.0:50002`; edit `HOST` and `PORT` in `config.py` to change it. Allow the chosen TCP port through the server firewall only for intended clients.

`SECRET_KEY` can be supplied as an environment variable; otherwise the application generates a random key at startup. This key does not provide user authentication.

## Browser usage

1. Select a serial port and its communication settings. Use **Refresh** to discover newly connected devices.
2. Click **Open Port**. Connection settings are locked while connected. Other clients must select matching settings to join the same port.
3. View received text or enable **HEX Display** for raw bytes. Switching modes affects future entries, not existing logs.
4. Enter a message and press Enter or click **Send**. Choose a text line ending, or enable **HEX** in the send controls for binary payloads.
5. To repeat a message, set an interval in milliseconds and enable **Timed Send**. Disable it to stop; disconnection also stops the timer.
6. Use **Save Log** while connected to download the visible log, or **Clear Log** to clear it. Click **Close Port** to disconnect.

The log is not a persistent server-side capture: old entries beyond the display limit are discarded. TX entries show this browser's send requests, not a device acknowledgement or a shared TX history.

## Testing without a physical device

The simulator scripts do not create virtual ports. First create a connected virtual serial port pair:

- **Windows:** use a tool such as com0com to create, for example, `COM16` and `COM17`.
- **Linux/macOS:** with `socat` installed, run the command below and note the two printed PTY paths. Keep the process running.

```sh
socat -d -d pty,raw,echo=0 pty,raw,echo=0
```

On Windows, start a simulator on one endpoint:

```powershell
# Periodic text sensor data and received-command logging
python tools\virtual_device.py COM16 --baudrate 115200

# Alternatively: binary HipNuc HI91 frames at 100 Hz
python tools\imu_virtual_device.py COM16 --baudrate 115200 --rate 100
```

Connect the browser to the other endpoint (`COM17`) at 115200 baud and 8N1. For the IMU simulator, enable **HEX Display**. Run only one simulator on a given endpoint. On Linux/macOS, use the corresponding `tools/` script path and replace the COM names with the PTY paths.

### Headless client

The Python client connects to the server, not directly to a local serial device. Its port argument names a port on the server:

```powershell
python tools\client.py COM17 --baudrate 115200
python tools\client.py COM17 --server http://192.168.1.10:50002 --hex
```

Additional serial options are `--bytesize`, `--parity` (`N/E/O/M/S`), and `--stopbits` (`1/1.5/2`). They must match any existing connection to that port. The supplied client listens and logs received data; it is not an interactive sender.

## Linux systemd deployment

`webserialmonitor.service` is a template with machine-specific paths and an account name. Before installation, edit `User`, `Group`, `WorkingDirectory`, and `ExecStart` to match your deployment and virtual environment. Ensure that account has serial-device access (often via the `dialout` group on Linux).

After editing the template and installing dependencies in that virtual environment:

```sh
sudo cp webserialmonitor.service /etc/systemd/system/webserialmonitor.service
sudo systemctl daemon-reload
sudo systemctl enable --now webserialmonitor.service
sudo systemctl status webserialmonitor.service
journalctl -u webserialmonitor.service -f
```

The provided entry point runs Werkzeug with `allow_unsafe_werkzeug=True`. The application has no built-in authentication or authorization and uses HTTP by default. Do not expose it directly to the public internet; restrict access to a trusted network or use an authenticated, HTTPS reverse proxy with Socket.IO/WebSocket support.

## Development

```sh
python -m pip install -r requirements.txt -r requirements-dev.txt
python -m pytest
```

`pytest.ini` selects `tests/` and enables automatic asyncio test handling. Tests cover configuration, HTTP routes, serial handlers, serial management, and utilities.

| Path | Purpose |
| --- | --- |
| `run.py`, `config.py` | Server entry point and listener configuration |
| `app/__init__.py` | Flask factory, page route, and `/api/list_ports` |
| `app/extensions.py` | Shared Socket.IO instance and serial connection state |
| `app/serial/handlers.py` | Connection lifecycle and send events |
| `app/serial/manager.py` | Async serial transport, receive decoding, and send queues |
| `app/utils.py` | Serial-port listing and utility helpers |
| `app/templates/`, `app/static/` | Browser interface, styles, and JavaScript |
| `tools/` | Text/IMU simulators and the headless client |
| `tools/example/imu_reader.py` | HipNuc frame parsing and serial-reader example |
| `tests/` | Automated tests |
| `webserialmonitor.service` | Linux service template |
