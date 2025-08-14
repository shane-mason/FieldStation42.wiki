# 🍳 Channel Recipes for FieldStation42

FieldStation42 is powerful and flexible, but that can make configuration a bit complex. This guide provides easy-to-follow "recipes" for common channel behaviors—just copy, tweak, and go!

---

## 📺 Recipe 1: Traditional Network Television

**Characteristics:**
- Rigid schedules (shows end on the hour/half-hour)
- Commercials and bumps between/within shows

**Config Example:**
```json
{
  "network_type": "standard",
  "schedule_increment": 30,
  "break_strategy": "standard",
  "commercial_free": false
}
```

| Option            | Description                                                                 |
|-------------------|-----------------------------------------------------------------------------|
| network_type    | "standard" (default), "loop", or "guide"                                   |
| schedule_increment | Show end times (e.g., 30 = on the hour/half-hour)                        |
| break_strategy  | `standard` = breaks throughout, `end` = breaks only at end                  |
| commercial_free | `false` = commercials + bumps, `true` = bumps only                          |

*If omitted, these defaults are used.*

---

## 🎬 Recipe 2: Movie Channel / Public Broadcasting

- No commercials, just a few bumps between features (like HBO, PBS)

**Config Example:**
```json
{
  "network_type": "standard",
  "schedule_increment": 5,
  "break_strategy": "end",
  "commercial_free": true
}
```
- `schedule_increment: 5` = breaks < 5 min
- `break_strategy: end` = all breaks at end
- `commercial_free: true` = only bumps

---

## 🚫 Recipe 3: No Breaks

- No commercials or bumps (e.g., C-SPAN, public access)

**Config Example:**
```json
{
  "network_type": "standard",
  "schedule_increment": 0
  "commercial_free": true
}
```
- `schedule_increment: 0` = no breaks at all

---

## 🔁 Recipe 4: Looping Channels

- Channel loops over a set of content in order (like bulletin boards)

**Config Example:**
```json
{
  "network_type": "loop"
}
```
- Looping channels ignore other break/commercial settings

**Quick Start:**
```sh
cp confs/examples/loop.json confs/
```

**Minimal Loop Channel Config:**
```json
{
  "station_conf": {
    "network_name": "MyLoop",
    "network_type": "loop",
    "channel_number": 2,
    "runtime_dir": "runtime/loop",
    "content_dir": "catalog/loop",
    "catalog_path": "catalog/loop.bin",
    "schedule_path": "runtime/loop_schedule.bin"
  }
}
```
- Files in `content_dir` are played in alpha-numeric order.

---

## 🗺️ Recipe 5: The Guide Channel

> **Note:** The guide channel is still in development and may change.

**Quick Start:**
```sh
cp confs/examples/guide.json confs/
```

**Minimal Guide Channel Config:**
```json
{
  "station_conf": {
    "network_name": "Guide",
    "network_type": "guide",
    "channel_number": 3,
    "runtime_dir": "runtime/guide",
    "play_sound": true,
    "sound_to_play": "runtime/path/file.mp3"
  }
}
```

### Guide Channel Appearance Options

Override any of these in your config:
```json
{
  "fullscreen": false,
  "width": 720,
  "height": 480,
  "window_decorations": false,
  "top_bg": "blue3",
  "bottom_bg": "blue4",
  "pad": 10,
  "messages": ["Hello FieldStation42\nGuide preview", "Cheers!\nFrom us to you!", "FieldStation42 Guide\nOn cable mode."],
  "message_rotation_rate": 10,
  "message_fg": "white",
  "message_font_family": "Arial",
  "message_font_size": 25,
  "images": [],
  "network_font_family": "Arial",
  "network_font_size": 12,
  "schedule_font_family": "Arial",
  "schedule_font_size": 12,
  "schedule_highlight_fg": "yellow",
  "schedule_fg": "white",
  "schedule_border_width": 4,
  "schedule_border_relief": "raised",
  "footer_messages": ["You are watching FieldStation42", "Now with cable mode."],
  "footer_height": 50,
  "schedule_row_count": 3,
  "normalize_title": true
}
```

- `fullscreen: true` ignores width/height
- `window_decorations: true` = normal window (good for debugging)

#### Messages & Images
- Images: upper left; Messages: upper right; both rotate at `message_rotation_rate` seconds
- Match number of images/messages to keep them aligned

**Example with custom messages/images:**
```json
{
  "station_conf": {
    "network_name": "Guide",
    "network_type": "guide",
    "channel_number": 3,
    "runtime_dir": "runtime/guide",
    "content_dir": "catalog/indie42_catalog/commercial/December",
    "messages": ["FieldStation42\nCable Entertainment", "Cheers!\nFrom us to you!", "FieldStation42 Guide\nOn cable mode."],
    "images": ["runtime/guide/image0.png", "runtime/guide/image1.png", "runtime/guide/image2.png"]
  }
}
```
> ⚠️ Make sure all paths exist, or the build/guide may fail to start.
