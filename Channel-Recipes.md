As FieldStation42 has grown and expanded, it has become very powerful and flexible. While this gives a lot of flexibility, it also makes it a bit more complex. In this tutorial, we'll show you how to configure stations for the behavior you are looking for.

## Recipe 1: Traditional network television

In this example, we want to create a channel that works like traditional television networks. These types of stations have the following charactaristics:

* Schedules are rather rigid, almost always ending in 30 minute increments
* Shows have commercials and bumps interspersed through and between shows 

This is the default behavior of channels - but can be explicitly specified with the following configuration options:

```json
  "network_type": "standard"
  "schedule_increment": 30,
  "break_strategy": "standard",
  "commercial_free": false,
```

* `network_type` determines options are "standard" "loop" and "guide" - if not specified it will default to standard.
* `schedule_increment` determines what end time will be scheduled for the show. If set to 30 minutes, shows will always end on the hour or half hour.
* `break_strategy` determines how breaks are scheduled. Setting this to standard means that commercials and bumps will be interspersed through the show, while setting it to 'end' would mean that they are only shown at the end of the feature.
* `commercial_free` determines if commercials or just bumps should be used to pad the time.

If you do not specify these values in your configuration file, the defaults shown above will be used.

## Recipe 2: Movie Channel or public broadcasting

In this scenario, no commercials are used and just a few bumps should be played between features. This is the way that movie channels and public broadcasting in the US works.

```json
  "network_type": "standard"
  "schedule_increment": 5,
  "break_strategy": "end",
  "commercial_free": true,
```
Setting `schedule_increment` to `5` will cause shows to be padded to end in 5 minute increments (1:00, 1:05, 1:10 etc) (which will ensure that breaks between shows are always less than 5 minutes). Setting `break_strategy:` to `end` will cause all break to happen at the end of the show instead of being interspersed evenly. Finally, setting `commercial_free` to `true` ensures that only bumps will be used to pad times.

## Recipe 3: No Breaks

In this scenario, no commercials or bumps are played at all, like in networks like CPAN, public access stations etc. Setting schedule_increment to 0 will result in no breaks at all (regardless of the values of `break_strategy` and `commercial_free`).

```json
  "network_type": "standard"
  "schedule_increment": 0
```

## Recipe 4: Looping Channels

In this scenario, the channel will loop over a set of content, playing each in order. This is similar to how community bulletin boards and informational channels work. 

```json
"network_type": "loop"
```

Setting network type to loop will override any other values since loop channels do not have commercials or breaks of any kind.

To get started, copy `loop.json` from `confs/examples/` into `confs` 

`cp confs/examples/loop.json confs/`

The example configuration provides the minimum configuration to enable a loop channel:

```json
{"station_conf" : {
    "network_name" : "MyLoop",
    "network_type" : "loop",
    "channel_number": 2,
    "runtime_dir" : "runtime/loop",
    "content_dir" : "catalog/loop",
    "catalog_path": "catalog/loop.bin",
    "schedule_path": "runtime/loop_schedule.bin"
}}
```

About `content_dir`: Files in this directory will be read into the catalog when you run `station_42.py` and will be played in alpha-numeric order. 

## Recipe 5: The Guide Channel

Note: The guide channel is still in development and subject to change.

Copy `guide.json` from `confs/examples/` into `confs` 

`cp confs/examples/guide.json confs/`

The example configuration provides the minimum configuration to enable the guide channel with the default view.

```json
{"station_conf" : {
    "network_name" : "Guide",
    "network_type" : "guide",
    "channel_number": 3,
    "runtime_dir" : "runtime/guide",
    "play_sound" : true,
    "sound_to_play": "runtime/path/file.mp3"
}}
```

The guide channel's appearance is controlled through a set of parameters. The default parameters can be overridden. To override a parameter, just put it into the configuration file with the new value. The following parameters (shown with their default values) are available:

```json

    "fullscreen": false
    "width" : 720,
    "height": 480,
    "window_decorations" : false

    "top_bg" : "blue3",
    "bottom_bg" : "blue4",

    "pad" : 10,

    "messages" : ["Hello FieldStation42\nGuide preview", "Cheers!\nFrom us to you!", "FieldStation42 Guide\nOn cable mode."],
    "message_rotation_rate" : 10,
    "message_fg" : "white",
    "message_font_family" : "Arial", 
    "message_font_size" : 25,

    "images": [],

    "network_font_family" : "Arial",
    "network_font_size" : 12,

    "schedule_font_family" : "Arial",
    "schedule_font_size" : 12,
    "schedule_highlight_fg" : "yellow",
    "schedule_fg" : "white",

    "schedule_border_width" : 4,
    "schedule_border_relief" : "raised",

    "footer_messages" : ["You are watching FieldStation42", "Now with cable mode."],
    "footer_height" : 50,

    "schedule_row_count" : 3,
    
    "normalize_title": true

```

### Note on Fullscreen
If fullscreen is set to false, you must set width and height. If fullscreen is set to true, it will ignore width and height.

Setting `window_decorations` to true will cause the guide channel to display with a title bar and buttons to close, minimize and maximize, like a normal window. This is useful for debugging, so is set to false by default.

### Note on Messages & Images

Images are displayed on the upper left side of the guide interface, while messages are displayed on the upper right. They rotate at the same rate, set to default of 10s. This way, if you have the same number of images as messages, they will stay aligned. The following shows an example configuration that overrides these values.

```json
{"station_conf" : {
    "network_name" : "Guide",
    "network_type" : "guide",
    "channel_number": 3,
    "runtime_dir" : "runtime/guide",
    "content_dir" : "catalog/indie42_catalog/commercial/December",
    "messages" : ["FieldStation42\nCable Entertainment", "Cheers!\nFrom us to you!", "FieldStation42 Guide\nOn cable mode."],
    "images": ["runtime/guide/image0.png", "runtime/guide/image1.png", "runtime/guide/image2.png"] 
}}
```
You have to make sure that all these paths exist, or the build will fail or the guide will fail to start.
