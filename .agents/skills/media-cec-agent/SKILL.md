---
name: media-cec-agent
description: >-
  Use this skill when modifying the Python remote media/CEC/telemetry agent in
  External/Agent/ or its C# counterpart MediaAgentMqttDriver.
---

# Python Media, HDMI-CEC & Telemetry Agent (`External/Agent/`)

`External/Agent/` runs on remote Linux/Raspberry Pi hosts (typically connected to a TV) and bridges system telemetry, VLC media playback, Wake-on-LAN, and HDMI-CEC over MQTT to [MediaAgentMqttDriver.cs](file:///home/hristo/dev/MyHome/Systems/Devices/Drivers/Mqtt/MediaAgentMqttDriver.cs).

## Files & Configuration

- Entry point: [External/Agent/main.py](file:///home/hristo/dev/MyHome/External/Agent/main.py) (reads INI `agent.cfg`, logs to stdout + rotating `agent.log`, runs `agent.update()` loop).
- Core logic: [External/Agent/agent.py](file:///home/hristo/dev/MyHome/External/Agent/agent.py) (`Agent` class).
- Helpers: [External/Agent/utils.py](file:///home/hristo/dev/MyHome/External/Agent/utils.py) (`try_catch`, `call_system`, `init_media_player`, `init_cec`).
- Dependencies: [External/Agent/requirements.txt](file:///home/hristo/dev/MyHome/External/Agent/requirements.txt) (`paho-mqtt`, `psutil`, `cec`, `python-vlc`, `wakeonlan`).
- Service unit: [External/Agent/agent.service](file:///home/hristo/dev/MyHome/External/Agent/agent.service) (systemd service running with `DISPLAY=:0`).

`agent.cfg` sections expected by `main.py` / `agent.py`:
- `[MQTT]`: `host`, `port`, `username`, `password` (Base64-encoded).
- `[AGENT]`: `update_interval` (minutes), `update_2_interval` (minutes), `sleep_time` (seconds).
- `[MEDIA]` (optional): `path*` keys for media directories, `tv_mac` (for Wake-on-LAN), `cec_source` (hex bytes, e.g. `2000` for HDMI 2).

## MQTT Topic & Payload Contract

`{hostname}` is `socket.gethostname()` (configured in MyHome as `MediaAgentMqttDriver.AgentHostName`):

### Published (`tele/{hostname}/...`)
- `FEATURES` (retained): `{"telemetry": true, "CEC": bool, "media": bool}`
- `SENSOR`: `cpu_temp`, `cpu_usage`, `mem_usage`, `disk_usage`, `net_sent`, `net_recv`
- `CEC_DEVICES` (retained): list of `{address: "<osd>_<id>", physical_address, cec_version, language, is_on}`
- `MEDIA_LIST` (retained): `{mediaPath: [[relPath, mtime], ...]}` filtered by `Agent.SupportedMediaFormats`
- `MEDIA`: `{"playing": mrl, "state": "State.*", "volume": int, "time": ms, "length": ms}`

### Subscribed (`cmnd/{hostname}/...`)
- `cmnd/{hostname}/media`: JSON object supporting `refresh`, `play` (wakes TV via WoL + CEC active source, sets `:subsdec-encoding=Windows-1251`, enters fullscreen), `stop` (seeks to `length - 100` to emit end state), `pause`, `volume`, `time`.
- `cmnd/{hostname}/cec`: JSON object `{"address": "<osd>_<id>", "command": "power_on|standby|transmit", "args": [...]}` (`transmit` converts last arg from hex string to `bytes`).

## Verification

- Keep topic names and JSON keys synchronized with `MediaAgentMqttDriver.cs`.
- Syntax-check Python changes: `python3 -m py_compile External/Agent/main.py External/Agent/agent.py External/Agent/utils.py`
