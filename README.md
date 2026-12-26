# FoxPico 1.0

A small server OS for the Raspberry Pi Pico W, written in MicroPython. It connects to WiFi, serves web pages, and is controlled from a USB shell or a BLE shell.

> Shell and installer messages are currently in Thai. Command names are in English.

## Features
- WiFi client mode, with a fallback access point (AP) if the connection fails at boot
- Web server for static pages in `/www`, plus a status endpoint at `/api/status`
- The same commands over USB serial and BLE (Nordic UART Service)
- PIN login for BLE
- LED, GPIO, temperature and file commands
- Installer that runs on your computer

## Requirements
- Raspberry Pi Pico W and a USB data cable
- MicroPython firmware for the **Pico W**
- A computer with Python 3

## Installation
1. Flash MicroPython: hold BOOTSEL while plugging in the board, then copy the `.uf2` file from
   https://micropython.org/download/RPI_PICO_W/ to the `RPI-RP2` drive.
2. Install the computer tools: `pip install mpremote bleak`
3. Close Thonny or any other program using the serial port.
4. In the `foxpico` folder, run `python install.py`

The installer asks for:

| Setting | Notes |
|---|---|
| WiFi name and password | 2.4 GHz only. Leave the name empty to use AP mode. |
| BLE name | 1-20 bytes, default `FoxPico` |
| BLE PIN | At least 6 digits |
| AP password | 8-63 characters. The AP is named `<BLE name>-AP`. |

| Command | Purpose |
|---|---|
| `python install.py` | New installation |
| `python install.py --update` | Update the code and keep your settings |
| `python install.py --uninstall` | Remove FoxPico and its settings |
| `--port COM5` | Add to any of the above to choose a serial port |

## Opening a shell

### USB
```
python -m mpremote repl
```
Press Enter to see the `fox>` prompt. Press `Ctrl` + `]` to leave.

If you see `>>>` instead, you are in the MicroPython REPL, where FoxPico commands do not work. Start FoxPico with:
```
import fox; fox.start()
```

### BLE from a computer
```
python foxble.py
python foxble.py --name MyFox
```
Enter your PIN when asked. Type `exit` to quit.

### BLE from a phone
Use an app that supports the Nordic UART Service, such as Serial Bluetooth Terminal (Bluetooth LE mode) or nRF Connect. Connect to the board, then send `login <PIN>`.

## Commands
| Command | Description |
|---|---|
| `help` | List commands |
| `status` | System overview |
| `uptime`, `mem`, `temp`, `log` | System information |
| `ip` | Show the IP address |
| `wifi scan` | Search for networks |
| `wifi set "SSID" "PASSWORD"` | Save WiFi settings |
| `wifi connect` | Connect to the saved network |
| `wifi status`, `wifi ap`, `wifi off` | Show status, start the AP, turn WiFi off |
| `web` | Web server status and URL |
| `web on`, `web off` | Start or stop the web server |
| `web port N` | Change the port |
| `web ls` | List web pages |
| `edit FILE` | Write a multi-line file. `.` saves, `.q` cancels. |
| `write FILE TEXT`, `append FILE TEXT` | Overwrite or add a line |
| `ls [DIR]`, `cat FILE`, `mkdir DIR`, `rm FILE` | File management |
| `led on\|off\|toggle` | Onboard LED |
| `gpio N [0\|1]` | Read or set GP0-22 and GP26-28 |
| `svc`, `svc start\|stop http\|ble` | Manage services |
| `reboot` | Restart the board |
| `exit` | USB only: leave FoxPico for `>>>` |
| `login PIN`, `logout` | BLE only |

## WiFi and web server
```
wifi set "MyHome" "my-password"
wifi connect
web
```
Open the URL shown by `web`. In AP mode the address is normally `http://192.168.4.1/`.

To create a page, type:
```
edit www/hello.html
<h1>Hello FoxPico</h1>
.
```
Then open `http://<ip>/hello.html` (add `:port` if you changed it).

Some phone apps do not send a newline, so they cannot send blank lines. Keep each line under about 500 bytes.

## Recovery
To skip FoxPico at boot, plug in the board and **then** hold BOOTSEL within 3 seconds.

## Security
- BLE traffic is not encrypted or paired. The PIN and commands are sent as plain text.
- The web server uses HTTP. Anyone on the same network can read the files in `/www`.
- Passwords are stored as plain text in `config.json` on the board.
- After 5 wrong PINs, BLE login is locked for 60 seconds.
- Use it on a home or lab network only. Do not expose it to the internet.

## Project layout
```
install.py        installer (runs on the computer)
foxble.py         BLE shell client (runs on the computer)
device/main.py    boot file
device/fox/       FoxPico modules
device/www/       web pages
```
