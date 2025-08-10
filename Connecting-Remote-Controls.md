# 📡 Changing Channel from a Script

FieldStation42 makes it easy for external scripts and programs to change the channel. The player (`field_player.py`) monitors `runtime/channel.socket` for JSON-formatted commands. This is a plain text file, so you can use a text editor or write to it from any script.

---

## 🔄 Channel Change Commands

**Direct tune to channel 42:**
```json
{"command": "direct", "channel": 42}
```

**Tune up one channel:**
```json
{"command": "up", "channel": -1}
```

**Tune down one channel:**
```json
{"command": "down", "channel": -1}
```

---

## 🐍 Example: Change Channel from Python

You can write a command to the socket file from your own script. Example in Python:

```python
import json

as_object = {"command": "direct", "channel": 42}
as_str = json.dumps(as_object)
with open('runtime/channel.socket', 'w') as fp:
    fp.write(as_str)
```

---

## 📺 Reading Player Status

The player also publishes its current status for external scripts to monitor. Status is published as JSON objects to `runtime/play_status.socket`.

**Example: Player is actively playing MyStation on channel 42**
```json
{"status": "playing", "network_name": "MyStation", "channel_number": 42, "timestamp": "2025-02-03T08:13:46.431558"}
```

**Example: Player is not playing**
```json
{"status": "stopped", "network_name": "", "channel_number": -1, "timestamp": "2025-02-03T08:13:46.431558"}
```

---

## ❓ Why Use a Plain Text File?

Plain text files are simple and accessible for all users, regardless of programming background. While there are some drawbacks (like the risk of reading a file mid-write), FieldStation42 is designed to be robust against these issues. For most use cases, the simplicity outweighs the risks.

> **Tip:** For advanced integration, FieldStation42 also provides a full webserver and API for channel changes and more. See the [Web Console and API guide](https://github.com/shane-mason/FieldStation42/wiki/Web-Console-and-API) for details.