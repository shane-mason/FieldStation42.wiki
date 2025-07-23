# 🖥️ On-Screen Display (OSD) Setup

FieldStation42 includes an On-Screen Display (OSD) feature to show the channel number and name when you change channels. (Future versions will integrate this with `field_player` startup, but for now, it runs separately.)

---

## ▶️ Running the OSD Service

1. Change to your FieldStation42 repo directory.
2. Activate your virtual environment.
3. Start the OSD service:

```sh
DISPLAY=:0 python3 fs42/osd/main.py
```

The OSD will update automatically when you change channels.

---

## ⚙️ Configuration

The OSD is highly configurable—location, font, color, and layout can all be customized. The default config is at `osd/osd.json`:

```json
[
  {
    "halign": "LEFT",
    "valign": "TOP",
    "font_size": 40,
    "text_color": [0, 255, 0, 200],
    "format_text": "{channel_number} - {network_name}"
  }
]
```

> More examples: see `osd/examples` in the repo.

---

## 🚦 Startup Configuration

To launch the OSD on boot, add this line to `hot_start.sh` (see the [Autostart guide](https://github.com/shane-mason/FieldStation42/wiki/Autostart-on-Rasberry-Pi)):

```sh
DISPLAY=:0 python3 fs42/osd/main.py 1>/dev/null 2>/dev/null & disown
```

> **Tip:** If it works from the command line but not from `hot_start.sh`, add a short sleep before starting:

```sh
# Start the field player, then wait
sleep 30
DISPLAY=:0 python3 fs42/osd/main.py 1>/dev/null 2>/dev/null & disown
```