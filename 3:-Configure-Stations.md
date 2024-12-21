This is where we bring it all together.

Each channel (or station) is a separate json file. Example configurations are provided in the `confs/examples` directory. Just copy the example json up into the `confs/` directory. You will want one json file for each station - stations will be loaded in alphabetical order.

## Channel Configuration Section

Here is the beginning of an example configuration for Channel1 that we made content for in the last section

```
{station_conf : {
    # basic human readable name for the channel
    'network_name' : "Channel1",
    # the number of the channel - used for ordering stations
    "channel_number": 1,

    # path to the catalog binary file to be stored
    'catalog_path' : "catalog/channel1_catalog.bin",
    # root directory for content for this station
    'content_dir' : "catalog/channel1",
    # must be inside or linked inside content_dir - these will be used to pad time in the video stream
    'commercial_dir' : "commercial",
    # must be inside or linked inside content_dir - these will be used to pad time in the video stream
    'bump_dir' : "bump",
    # list of directories (tags) intended to be stitched clips vs full content in a single file
    'clip_shows' : ["some_show", "some_clip_show"],
    # list of directories that contain content between one and two hours
    "two_hour" : ["movie", "documentary"],

    # runtime dir for this station - where schedules etc will be stored
    'runtime_dir' : "runtime/channel1",
    # path to output the weekly schedule
    'schedule_path': "runtime/channel1_schedule.bin",

    #a video to be used at sign-off time (played once)
    'sign_off_video': "catalog/anthem_signoff.mp4",
    #a video to be looped when the channel is offair
    'off_air_video': "catalog/off_air_pattern.mp4",
    #an image to be used when the station is experiencing technical difficulties
    "standby_image": "runtime/standby.png",

...
```
Let's take a closer look at these configuration options:

* `network_name`: The display name for the station and can be any valid text string.
* `channel_number`: The number of the channel on the dial - this is used for ordering channels when switching channels.
* `catalog_path`: FieldStation42 generated this file after it inspecting videos stored in the content folders - it is a binary file that stored metadata about each video and is used to generate schedules. Each station should have a uniquely named catalog_path.
* `content_dir`: The top level folder for your stations content. See the section on content for more information on how these folders should be laid out.
* `commercial_dir`: Path to the folder that holds commercials for the station. This folder should be a sub-folder of `content_dir`. This folder should contain a mix of content with duration between 15 to 90 seconds each.
* `bump_dir`: Path to the folder that hold station promos and bumps for the station. This folder should be a sub-folder of `content_dir` and should contain a mix of content with duration between 2 and 90 seconds to enable schedules that fit to the time slots.
* `clip_shows`: A list of folders inside `content_dir` that should be treated as a clip show. Clip shows are different from regular shows in that instead of being made of full episodes that get commercials cut into them, they are made up of shorter clips that will be put together with commercials between them. You should want this when its important that commercials don't get put into the middle of a segment - like a music video or sketch comedy.
* `two_hour`: A list of folders inside `content_dir` that contain feature length content (like movies) that are up to two hours in length. Content in these directories will be padded to a two hour block rather than the normal 1 hour.
* `runtime_dir`: Path to the folder that will be used to store the weekly schedule for the station. Its a good practice to leave this inside a folder like `runtime/channel_name` unless you have a good reason to do something different. If the folder doesn't exist, FieldStation42 will attempt to create it.
* `schedule_path`: Path to the binary representation of the schedule. This is used by the user interface (UX) to view station schedules. Its a good practice to name this `runtime/channel_name_schedule.bin` unless you have a good reason.
* `sign_off_video`: A video that will be played once for the channel if a sign-off event is specified. This might be the national anthem, a station promo or whatever works for you. It should be under 1 hour in length. The remainder of the hour that has the sign off event will be filled with the `off_air_video`.
* `off_air_video`: A video that will looped when the station is off air. A station is off air anytime that there is no scheduled content.
* `standby_image`: A static image that will be played if the station has technical difficulties and can't restart itself within 2 seconds.

Note on tags listed in `two_hour` slots - these videos can be any length under 2 hours. The shorter they are, the more commercials and bumps that will be added to pad.

## Schedule Configuration Section
Schedules are configured in the `'monday'` through ``sunday'` elements of station_conf and have the following structure:

```
    'monday': {
        # will play random content from the content/morning path
        '7': {'tags': 'morning'},
        # will play random content from the content/morning path
        '8': {'tags': 'morning'},
        # will play random content from the content/cartoon path
        '9': {'tags': 'cartoon'},
        # will play random content from the content/gameshow path
        '10': {'tags' : 'gameshow'},
        '11': {'tags' : 'gameshow'},
        '12': {'tags' : 'daytime'},
        '13': {'tags' : 'daytime'},
        '14': {'tags' : 'daytime'},
        '15': {'tags' : 'classic'},
        # since movie was listed as a two_hour tag, the next hour can be ignored
        '16': {'tags' : 'movie'},
        '17': {"continued": true},
        '18': {'tags' : 'news'},
        '19': {'tags' : 'gameshow'},
        '20': {'tags' : 'sitcom'},
        # since this is a clip show, will stitch random clips from content/some_clip_show
        '21': {'tags' : 'some_clip_show'},
        '22': {'tags' : 'prime'},
        '23': {'tags' : 'news'},
        '0': {'tags' : 'late'},
        '1': {'tags' : 'late-late'},
        '2': {'tags' : 'classic'}
        '3': {'event' : 'signoff'}
    },
```
In generalized terms, we use a scheme where the hours number is used as the key and the value points to a 'tag' or path of the form: `catalog/channel1/tag`

## Additional Details

### About station runtime directories
This is where each stations schedule will be stored and read from. You will need to create these directories if they do not exist.

### About Station Catalogs
Station catalogs are a binary representation of the video files stored in the stations content directories. When weekly schedules are being created, if a stations does not have a catalog.bin file, one will be created by recursively searching the stations configured `content_dir` for mp4 files. Each video file is inspected for length and other metadata and stored by indexed tags (directory names) in the station's configured `catalog_path`.

*NOTE:* If you update your content, you will need to rebuild the catalog using `station_42.py` with the `--rebuild_catalog` option specified.

### About Sign Off events
A signoff event is specified by assigning a time slot to `{'event' : 'signoff'}` and will cause the video file specified by `sign_off_video` to be played once at the top of the hour. If `off_air_video` is specified, then the remainder of the hour will be filled by looping `off_air_video`. These video files are not provided by FieldStation42, so you'll need to add your own if you want to use them in your setup. If you don't want to use them, just remove them from the configurations.

### About Off Air time
If a time slot is not specified, it will be considered as off-air for schedule creation. If `off_air_video` is specified, then the slot will be filled by looping `off_air_video`.

* [4: Generate schedules](https://github.com/shane-mason/FieldStation42/wiki/4:-Generate-Schedules)
* [5: Watch TV](https://github.com/shane-mason/FieldStation42/wiki/5:-Watch-TV)
