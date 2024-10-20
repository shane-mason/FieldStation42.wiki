This is where we bring it all together.

Each channel is a separate json file. Example configurations are provided in the `confs/examples` directory. Just copy the example json up into the `confs/` directory. You will want one json file for each station - stations will be loaded in alphabetical order.

## Channel Configuration Section

Here is the beginning of an example configuration for Channel1 that we made content for in the last section

```
{station_conf : {
    # basic human readable name for the channel
    'network_name' : "Channel1",
    # path to the catalog binary file to be stored
    'catalog_path' : "catalog/channel1_catalog.bin",
    # root directory for content for this station
    'content_dir' : "catalog/channel1",
    # runtime dir for this station - where schedules etc will be stored
    'runtime_dir' : "runtime/channel1",
    # path to output the weekly schedule
    'schedule_path': "runtime/channel1_schedule.bin",
    # must be inside or linked inside content_dir - these will be used to pad time in the video stream
    'commercial_dir' : "commercial",
    # must be inside or linked inside content_dir - these will be used to pad time in the video stream
    'bump_dir' : "bump",
    # list of directories (tags) intended to be stitched clips vs full content in a single file
    'clip_shows' : ["some_show", "some_clip_show"],
    # list of directories that contain content between one and two hours
    "two_hour" : ["movie", "documentary"],
    #a video to be used at sign-off time (played once)
    'sign_off_video': "catalog/anthem_signoff.mp4",
    #a video to be looped when the channel is offair
    'off_air_video': "catalog/off_air_pattern.mp4",
...
```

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
