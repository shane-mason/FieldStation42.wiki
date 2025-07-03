This is where we bring it all together.

Each channel (or station) is specified as a separate json file. Example configurations are provided in the `confs/examples` directory. Just copy the example json up into the `confs/` directory. You will want one json file for each station - stations will be loaded in order of their channel number. The guide covers the details of channel configuration. 

If you are looking for how to get your channel to behave in a specific way, see the [Channel Recipe Guide](https://github.com/shane-mason/FieldStation42/wiki/Channel-Recipes).

## Channel Configuration Section

Here is the beginning of an example configuration for station1 that we made content for in the last section

```json
{"station_conf" : {
    "network_name" : "station1",
    "channel_number": 1,
    "network_type": "standard",

    "schedule_increment": 30,
    "break_strategy": "standard",
    
    "catalog_path" : "catalog/indie42_catalog.bin",
    "content_dir" : "catalog/indie42_catalog",
    "commercial_dir" : "commercial",
    "bump_dir" : "bump",
    "clip_shows" : [""],

    "runtime_dir" : "runtime/indie42",
    "schedule_path": "runtime/indie42_schedule.bin",
    "sign_off_video": "runtime/signoff.mp4",
    "off_air_video": "runtime/off_air_pattern.mp4",
    "standby_image": "runtime/standby.png",
    "be_right_back_media" : "runtime/brb.png",
...
```
Let's take a closer look at these configuration options:

* `network_name`: The display name for the station and can be any valid text string but MUST be unique across all your stations.
* `channel_number`: The number of the channel on the dial - this is used for ordering channels when switching channels.
* `network_type`: The type of network, options include `standard`, `guide` and `loop` - these types are discussed below.
* `schedule_increment`: Specify in minutes what increments shows should be buffered to. The default is 30 minutes if not set, which means that shows will be buffered to end in 30 minute increments. If you do not want to use any commercials or bumps at all, set this to 0.
* `commercial_free` : Bumps will be used to fill the gaps - no commercials will be used for this station if set to true.
* `break_strategy`: The strategy that should be used for ads and station breaks when `schedule_increment` is not 0. Options include 'standard' and 'end'. With `standard`, commercials and bumps are interspersed within the show. If set to `end`, all breaks will be put at the end of the show.
* `catalog_path`: FieldStation42 generates this file after it inspecting videos stored in the content folders - it is a binary file that stored metadata about each video and is used to generate schedules. Each station should have a uniquely named catalog_path.
* `content_dir`: The top level folder for your stations content. See the section on content for more information on how these folders should be laid out.
* `commercial_dir`: Path to the folder that holds commercials for the station. This folder should be a sub-folder of `content_dir`. This folder should contain a mix of content with duration between 15 to 90 seconds each.
* `bump_dir`: Path to the folder that hold station promos and bumps for the station. This folder should be a sub-folder of `content_dir` and should contain a mix of content with duration between 2 and 90 seconds to enable schedules that fit to the time slots.
* `clip_shows`: A list of folders inside `content_dir` that should be treated as a clip show. Clip shows are different from regular shows in that instead of being made of full episodes that get commercials cut into them, they are made up of shorter clips that will be put together with commercials between them. You should want this when its important that commercials don't get put into the middle of a segment - like a music video or sketch comedy. The default duration is one hour. Clip shows can also be a object that specifies a duration in minutes:

```json
"clip_shows" : [{"tags" : "quickshow", "duration": 30}, "variety"}],
```

* `runtime_dir`: Path to the folder that will be used to store the weekly schedule for the station. Its a good practice to leave this inside a folder like `runtime/channel_name` unless you have a good reason to do something different. If the folder doesn't exist, FieldStation42 will attempt to create it.
* `schedule_path`: Path to the binary representation of the schedule. This is used by the user interface (UX) to view station schedules. Its a good practice to name this `runtime/channel_name_schedule.bin` unless you have a good reason.
* `sign_off_video`: A video that will be played once for the channel if a sign-off event is specified. This might be the national anthem, a station promo or whatever works for you. It should be under 1 hour in length. The remainder of the hour that has the sign off event will be filled with the `off_air_video`.
* `off_air_video`: A video that will looped when the station is off air. A station is off air anytime that there is no scheduled content.
* `standby_image`: A static image that will be played if the station has technical difficulties and can't restart itself within 2 seconds.
* `be_right_back_media`: An image or movie file that will be played if there are small gaps at the end of a show before the next scheduled time. This can happens when it can't find filler content (commercials) to fill short gaps (10 to 20 seconds). Any movie files used for this should be at least 30 seconds long.
* `break_duration`: Target duration for commercial breaks in seconds - defaults to 120 seconds.
* `panscan`: If you want to use panscan functionality in MPV, define this parameter and set it to the correct float value. A value of 1.0 will fill top/bottom ad left/right. 
* `video_keepaspect`: If you want to tell MPV to not keep the videos aspect ratio, but to try and fill the screen, set this to false. It will be true if not set.
* `video_scramble_fx`: If you want to make the channel into a scrambled channel, set this field to one of the valid values `horizontal_line`, `diagonal_lines`,`static_overlay`,`pixel_block`,`color_inversion`,`severe_noise`,`wavy` or `random_block`. See below for details.

For more details on how to use these configuration options to make the channel behavior what you are looking for, see the [Channel Recipe Guide](https://github.com/shane-mason/FieldStation42/wiki/Channel-Recipes)

## Schedule Configuration Section
Schedules are configured in the `monday` through `sunday` elements of the station configuration and have the following structure:

```json
    "monday": {
        "0": {"tags" : "late"},
        "1": {"tags" : "late"},
        "2": {"tags" : "late"},
        "3": {"event" : "signoff"}

        "7":  {"tags": "cartoon"},
        "8":  {"tags": "cartoon"},
        "9":  {"tags": "sitcom"},
        "10": {"tags" : "gameshow"},
        "11": {"tags": "gameshow"},
        "12": {"tags" : "movie"},
        "13": {"tags": "movie"},
        "14": {"tags" : "sitcom"},
        "15": {"tags" : "sitcom"},
        "16": {"tags" : "sitcom"},
        "17": {"tags" : "movie"},
        "18": {"tags" : "movie"},
        "18": {"tags": ["news", "gameshow"]},
        "19": {"tags": ["gameshow", "sitcom"]},
        "20": {"tags" : "sitcom"},
        "21": {"tags" : "sitcom"},
        "22": {"tags" : "special", "start_bump": "caps/sb.mp4", "end_bump": "caps/eb.mp4"},
        "23": {"tags" : "movie"},
    },
```
In generalized terms, we use a scheme where the hour number is used as the key and the value points to a 'tag' or path of the form: `catalog/channel1/tag` - Tags are hints that the scheduler will use to select content as it builds out the schedule. 

If you want to split an hour, you can use a json array of 2 different tags - as seen above `"18": {"tags": ["news", "gameshow"]}`. In this case, at 18:00 a video from the `news` folder will be selected. If it is under an hour in length, an video from the `gameshow` folder will be selected next. 


### Multiple Shows Per Slot
In the case of an array of tags with length 2, if the scheduler is looking for a show to play between `:00 and :29.9` minutes past the hour, it will choose a show in the first tag. If it is looking for a show to play between `:30` and `:59.9` minutes past the hour, it will choose from the second tag. If the show selected from the first tag is longer than the hour slot, no show from the second tag will be selected.

### Start Bumps & End Bumps
You can specify video files to play at the start of a programming block and/or at the end of a block. This is especially useful for programming blocks that need their own branding. A good example from US Cable would be Toonami or Adult Swim, where the programming blocks started and ended with a specific bump.

The following will play a start and end bump in the same slot:

```json
"20": {"tags" : "adult_swim", "start_bump": "caps/sb.mp4", "end_bump": "caps/eb.mp4"},
```

The following will play a start bump in one time slot and an end bump in a different time slot. This pattern wraps a time block in start and end bumps - allowing you to simulate programming blocks like Toonami and Adult Swim.

```json
"22": {"tags" : "adult_swim", "start_bump": "caps/sb.mp4"},
"23": {"tags" : "adult_swim"},
"24": {"tags" : "adult_swim", "end_bump": "caps/eb.mp4"},
```

To use this, file paths are relative to the stations content dir. So, in this case, I have a folder named caps inside of this stations content folder. Use a different folder than your standard bump folder and don't use the folder as a tag, or else your start and end bumps could be used in normal programming. The catalog will scan the time slots in the station config and any start or end bumps it finds referenced will get put into the catalog and then used in scheduling.

There is a caveat:

- Base content duration + start and end bump duration should not exceed the time slot or it will cause a scheduling logic error or schedule overflows

### Playing Series in Sequences
FieldStation42 supports playing series in a sequence, based on the alpha-numeric ordering of the video files on disk. Sequences are named, so that you can have multiple sequences with the same name. Sequences are declared in time slots in your station's configuration file, like so:

```json
"21": {"tags" : "my_show", "sequence": "my_sequence"},
```

For more information on how to order your shows to be played as a series, [see this wiki page](https://github.com/shane-mason/FieldStation42/wiki/Playing-Series-in-Sequence).

## Additional Details

### About scheduler_increment
Liquid Scheduler allows full controls over scheduler increments by introducing the configuration concept of `schedule_increment=N` where N is the number of minutes in duration. Meaning, schedules will be generated to always end on those increments. For example, traditional networks tend to use 30 minute blocks, meaning most shows are 30, 60, 90 or 120 minutes in length, but may occasionally go to longer, but always tend to end on an even increment of 30 minutes. A movie channel may only have 5 minute increments with a few short bumps in between. Other channels may have no buffering, breaks or station identifications at all.

Liquid Scheduler does not have a built-in concept of how long a show should be. When determining what show to play in a specific time slot, it will read the tag hints from the configuration file and then ask the catalog for content that fulfills the hints. The duration of the show is determined by the duration of the video and the value of `schedule_increment`

* By default shows are set to end in 30 minute increments
* * A 22 minute video will be buffered to 30 minutes in length
* * A 47 minute video will be buffered to 60 minutes in length
* * A 78 minute video will be buffered to 90 minutes in length and so on
* Set `schedule_increment=N` and shows will be be buffered to end in N minute increments
* * If N=5 a 22 minute show will be 25 min and a 47 min show will be 50 
* * If N=0, the schedule will not be buffered with commercials or bumps
* Works with existing configurations - no updates required for default.

### About station runtime directories
This is where each stations schedule will be stored and read from. You will need to create these directories if they do not exist.

### About Station Catalogs
Station catalogs are a binary representation of the video files stored in the stations content directories. When weekly schedules are being created, if a stations does not have a catalog.bin file, one will be created by recursively searching the stations configured `content_dir` for mp4 files. Each video file is inspected for length and other metadata and stored by indexed tags (directory names) in the station's configured `catalog_path`.

*NOTE:* If you update your content, you will need to rebuild the catalog using `station_42.py` with the `--rebuild_catalog` option specified.

### About Clip Shows

By default, clip shows are one-hour long. In this example, `quickstop` will be 30 minutes since it specifies a duration, but `variety` will target 60 minutes as the default.

```json
"clip_shows" : [{"tags" : "quickstop", "duration": 30}, "variety"}],
```

In the following case, both will have 30 minute target runtimes:

```json
"clip_shows" : [{"tags" : "quickstop", "duration": 30}, {"tags" : "variety", "duration": 30}],
```
and you can use them alone or together like this in the schedule:

```json
        "11": {"tags" : "quickstop"},
        "12": {"tags": ["variety", "quickstop"]},
        "13": {"tags" : "variety"},
```

Which will results in 2 episodes of `quickstop` during the 11 slot, an episode of `variety` at noon, an episode of `quickstop` at 12:30 then two episodes of `variety` starting at 13:00 and 13:30.

For the actual target for the duration of main content, it looks at your stations break strategy and then calculates how much of the slot to fill with content clips vs breaks. With a traditional network with commercials and bumps, it will try and fill 73% of the specified minutes with actual content and the rest with breaks. If it is commercial free, it will try to fill 95% and if commercial and break free (where `schedule_increment = 0`), then it will try to fill the entire duration.

### About Sign Off events
A signoff event is specified by assigning a time slot to `{'event' : 'signoff'}` and will cause the video file specified by `sign_off_video` to be played once at the top of the hour. If `off_air_video` is specified, then the remainder of the hour will be filled by looping `off_air_video`. These video files are not provided by FieldStation42, so you'll need to add your own if you want to use them in your setup. If you don't want to use them, just remove them from the configurations.

### About Off Air time
If a time slot is not specified, it will be considered as off-air for schedule creation. If `off_air_video` is specified, then the slot will be filled by looping `off_air_video`.


* [4: Generate schedules](https://github.com/shane-mason/FieldStation42/wiki/4:-Generate-Schedules)
* [5: Watch TV](https://github.com/shane-mason/FieldStation42/wiki/5:-Watch-TV)

### About Scrambled Channels

Scrambled channels apply an FFMPEG filter to the video stream. The following filters are available:

- `horizontal_line` - classic cable horizontal line scrambling
- `diagonal_lines` - deep scrambling effect with good obfuscation
- `static_overlay` - static distortion overlay with rapid effects and pink saturation
- `pixel_block` - heavy pixelation with random blocks
- `color_inversion` - horizontal bars with inverted colors
- `severe_noise` - intense noise with green saturation
- `wavy` - a neat wavy pattern with good obfuscation
- `random_block`- random block replacement distortion

Example:

```json
"video_scramble_fx": "horizontal_line",
```
