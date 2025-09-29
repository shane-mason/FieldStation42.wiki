
# Configuring Stations

Each channel (or station) is defined by a separate JSON file. Example configurations are provided in the `confs/examples` directory. Copy an example JSON file into the `confs/` directory and edit it for your station. You will want one JSON file per station. Stations are loaded in order of their `channel_number`.

For advanced behaviors and tips, see the [Channel Recipe Guide](https://github.com/shane-mason/FieldStation42/wiki/Channel-Recipes).


## Channel Configuration

Here is the start of an example configuration for `station1`:

```json
{
  "station_conf": {
    "network_name": "station1",
    "channel_number": 1,
    "network_type": "standard",
    "schedule_increment": 30,
    "break_strategy": "standard",
    "content_dir": "catalog/indie42_catalog",
    "commercial_dir": "commercial",
    "bump_dir": "bump",
    "clip_shows": [""],
    "sign_off_video": "runtime/signoff.mp4",
    "off_air_video": "runtime/off_air_pattern.mp4",
    "standby_image": "runtime/standby.png",
    "be_right_back_media": "runtime/brb.png"
    // ...
  }
}
```

### Configuration Options Explained


| Option | Description |
|--------|-------------|
| **network_name** | (Required) Display name for the station. Must be unique across all stations. |
| **channel_number** | (Required) The channel number (used for ordering and switching). |
| **network_type** | (Required) Type of network. Options: `standard`, `guide`, `loop`. |
|**schedule_offset** | Offset in minutes from the start of the hour. If you set this to 5 for example, showtimes will have 5-minute offsets (so 12:05, 12:35, 1:05, and so on)
| **schedule_increment** | (minutes) Shows are buffered to end on these increments. Default is 30. Set to 0 for no commercials or bumps. For more details, see [advanced scheduling options](https://github.com/shane-mason/FieldStation42/wiki/Advanced-Scheduling-Options). |
| **commercial_free** | If true, only bumps are used to fill gaps (no commercials). |
| **break_strategy** | How ads and breaks are scheduled. `standard` (interspersed), `end` (all at end of show) and `center` (all in middle). |
| **content_dir** | (Required) Top-level folder for this station's content. |
| **commercial_dir** | (Required unless commercial_free) Folder for commercials (should be a subfolder of `content_dir`). Include a mix of 15–90 second clips. |
| **bump_dir** | (Required) Folder for station promos/bumps (should be a subfolder of `content_dir`). Include a mix of 2–90 second clips. |
| **clip_shows** | List of folders inside `content_dir` to treat as clip shows and optional duration for the show. |
| **sign_off_video** | Video played once for a sign-off event (e.g., national anthem, promo). Should be under 1 hour. The rest of the hour is filled with `off_air_video`. |
| **off_air_video** | Looped video when the station is off-air (no scheduled content). |
| **standby_image** | Static image shown if the station has technical difficulties and can't restart within 2 seconds. |
| **be_right_back_media** | Image or video played for small gaps (10–20 seconds) at the end of a show. Videos should be at least 30 seconds long. |
| **break_duration** | Target duration for commercial breaks (seconds). Default: 120. |
| **panscan** | Set to a float value (e.g., 1.0) to enable MPV panscan (fills top/bottom and left/right). |
| **video_keepaspect** | Set to false to disable aspect ratio correction (default: true). |
| **video_scramble_fx** | Set to one of: `horizontal_line`, `diagonal_lines`, `static_overlay`, `pixel_block`, `color_inversion`, `severe_noise`, `wavy`, `random_block`, `chunky_bloc to scramble the channel (see below). |
| **station_fx** | A user defined video filter that is used for the channel - must be a well-formed FFMPEG video filter. Will be ignored if video_scramble_fx is set.


For more details and advanced usage, see the [Channel Recipe Guide](https://github.com/shane-mason/FieldStation42/wiki/Channel-Recipes) and [advanced scheduling options](https://github.com/shane-mason/FieldStation42/wiki/Advanced-Scheduling-Options).


## Schedule Configuration

Schedules are set in the `monday` through `sunday` elements of the station configuration. Example:

```json
  "monday": {
    "0": {"tags": "late"},
    "1": {"tags": "late"},
    "2": {"tags": "late"},
    "3": {"event": "signoff"},
    "7": {"tags": "cartoon"},
    "8": {"tags": "cartoon"},
    "9": {"tags": "sitcom"},
    "10": {"tags": "gameshow"},
    "11": {"tags": "gameshow"},
    "12": {"tags": "movie"},
    "13": {"tags": "movie"},
    "14": {"tags": "sitcom"},
    "15": {"tags": "sitcom"},
    "16": {"tags": "sitcom"},
    "17": {"tags": "movie"},
    "18": {"tags": "movie"},
    "18": {"tags": ["news", "gameshow"]},
    "19": {"tags": ["gameshow", "sitcom"]},
    "20": {"tags": "sitcom"},
    "21": {"tags": "sitcom"},
    "22": {"tags": "special", "start_bump": "caps/sb.mp4", "end_bump": "caps/eb.mp4"},
    "23": {"tags": "movie"}
  }
```

Each hour is a key, and the value is a tag or path (e.g., `catalog/channel1/tag`). Tags are hints for the scheduler to select content.

To split an hour, use an array of tags (e.g., `"18": {"tags": ["news", "gameshow"]}`). At 18:00, a video from `news` is selected; if it's under an hour, a video from `gameshow` is added.

### Clip Shows
Clip shows are made of short clips with commercials between them (useful for music videos, sketch comedy, etc.). To mark a directory as a clip show, you can just specify the path. The default duration is 1 hour, but can also specify a duration:

  ```json
  "clip_shows": [{"tags": "quickshow", "duration": 30}, "variety"]
  ```
Both `quickshow` and `variety` are directories in the stations content directory, so when they are referenced as tags in the timeslots, a clip show will be constructed. Quickshow will be 30 minutes long and variety will default to one hour.

### Multiple Shows Per Slot
If you use two tags in an array, the scheduler will:
- Use the first tag for the first half-hour (`:00–:29.9`)
- Use the second tag for the second half-hour (`:30–:59.9`)
If the first show is longer than the slot, the second tag is skipped.


### Start Bumps & End Bumps
You can specify video files to play at the start and/or end of a programming block. This is useful for branded blocks (e.g., Toonami, Adult Swim).

**Start and end bump in the same slot:**
```json
"20": {"tags": "adult_swim", "start_bump": "caps/sb.mp4", "end_bump": "caps/eb.mp4"}
```

**Start and end bump in different slots (wraps a block):**
```json
"22": {"tags": "adult_swim", "start_bump": "caps/sb.mp4"},
"23": {"tags": "adult_swim"},
"24": {"tags": "adult_swim", "end_bump": "caps/eb.mp4"}
```

Paths are relative to the station's content directory. Use a separate folder for these bumps (not your standard bump folder) and don't use it as a tag, or the bumps may be used in normal programming.

**Note:** Base content duration + start/end bump duration must not exceed the time slot, or scheduling errors may occur.

### Auto-Generated Bumps
To use auto-generated bumps, just add an autobump configuration:

```json
"autobump": {
    "title": "Muzik TV",
    "subtitle": "Just Music Videos",
    "variation": "retro",
    "detail1": "All day, every day",
    "detail2": "80s and 90s hits",
    "detail3": "On Channel 20",
    "bg_music": "logo0.mp4",
    "strategy": "both"
},
```
There are 4 named variations (retro, terminal, modern and corporate) and lots of CSS theme overrides you can set in the config. FieldStation42 ships with 7 sound logos (logo0.mp4 - logo6.mp3) that you can use, or add your own. You can set background images as well as override all CSS. Strategy can be `both`, `start` (next up bump played at start or break, normal bump from bump_dir is played at end) or `end` (normal bump from bump_dir played at start of break and autobump at end of break). See the [autobump README](https://github.com/shane-mason/FieldStation42/blob/main/fs42/fs42_server/static/bump/README.md) for more details on how to use autobumps.

### Playing Series in Sequence
You can play a series in order, based on the alphanumeric order of video files. Sequences are named, so you can have multiple sequences with the same name. Example:

```json
"21": {"tags": "my_show", "sequence": "my_sequence"}
```

For more, see: [Playing Series in Sequence](https://github.com/shane-mason/FieldStation42/wiki/Playing-Series-in-Sequence).


## Additional Details


### About schedule_increment
`schedule_increment` controls how shows are buffered to end on even increments (in minutes). For example, traditional networks use 30-minute blocks, so most shows end on a 30-minute mark. Movie channels may use 5-minute increments. If set to 0, there is no buffering or breaks.

- By default, shows end in 30-minute increments:
  - 22 min video → buffered to 30 min
  - 47 min video → buffered to 60 min
  - 78 min video → buffered to 90 min
- Set `schedule_increment=N` to use N-minute increments:
  - N=5: 22 min → 25 min, 47 min → 50 min
  - N=0: no buffering, no commercials/bumps


### About Station Runtime Directories
Each station's schedule is stored and read from its runtime directory. Create these directories if they do not exist.


### About Station Catalogs
Station catalogs are binary files representing the video files in each station's content directory. If a station does not have a `catalog.bin`, one is created by scanning the `content_dir` for video files. Each file is indexed by tag (directory name).

**Note:** If you update your content, rebuild the catalog with:
```bash
python3 station_42.py --rebuild_catalog
```


### About Clip Shows
By default, clip shows are 1 hour long. You can specify a different duration per show:

```json
"clip_shows": [{"tags": "quickstop", "duration": 30}, "variety"]
```

Or set both to 30 minutes:

```json
"clip_shows": [{"tags": "quickstop", "duration": 30}, {"tags": "variety", "duration": 30}]
```

You can use them in the schedule like this:

```json
"11": {"tags": "quickstop"},
"12": {"tags": ["variety", "quickstop"]},
"13": {"tags": "variety"}
```

The scheduler fills the slot with content and breaks according to your break strategy:
- With commercials/bumps: ~73% content, rest breaks
- Commercial-free: ~95% content
- No breaks (`schedule_increment=0`): fills entire duration with content


### About Sign Off Events
Assign a time slot to `{"event": "signoff"}` to play the `sign_off_video` at the top of the hour. The rest of the hour is filled with `off_air_video` (if specified). You must provide your own video files for these events.


### About Off-Air Time
If a time slot is not specified, it is considered off-air. If `off_air_video` is set, the slot is filled by looping that video.



---

### About Scrambled Channels

Scrambled channels apply an FFMPEG filter to the video stream. Available filters:
- `horizontal_line`: classic cable horizontal line scrambling
- `diagonal_lines`: deep scrambling, good obfuscation
- `static_overlay`: static distortion overlay, rapid effects, pink saturation
- `pixel_block`: heavy pixelation, random blocks
- `color_inversion`: horizontal bars, inverted colors
- `severe_noise`: intense noise, green saturation
- `wavy`: wavy pattern, good obfuscation
- `random_block`: random block replacement distortion
- `chunky_scramble`: a complex and realistic scramble effect

Example:
```json
"video_scramble_fx": "horizontal_line"
```

---

- [4: Generate schedules](https://github.com/shane-mason/FieldStation42/wiki/4:-Generate-Schedules)
- [5: Watch TV](https://github.com/shane-mason/FieldStation42/wiki/5:-Watch-TV)
