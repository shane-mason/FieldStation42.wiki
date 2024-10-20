Channels need schedules to run - station schedules span Monday-Sunday and are stored in the station's configured `runtime_dir`. To generate a new schedule for the current week, change to the top level of the report and activate the python virtual environment with:

`source env/bin/activate`

To build the schedule, run:

`python3 station_42.py`

This process will load each stations catalog and uses the schedule configuration to build a series of .json files in the station's configured `runtime_dir` of the form `day_hour.json` - for example: saturday_10.json would be the schedule for saturday at 10:00 am. These json files are essentially playlists that relate directly to the `saturday`->`10`; a random video with a low play count from the directory specified by the tag will be picked as the base video. If it is less than 30 minutes long, a second video will be selected from the same directory to round out the hour. Commercials and station bumps cut into playlist to build out to the full hour timeslot. Several different scheduling strategies are used to cut-in commercials and bumps, depending on the amount of time needed to fill. Selected shows have their playcounts incremented so they are less likely to be selected next.

Important Note: This step will be incorporated with the player and not required to run individually soon. When that happens, if there is no schedule or the schedule is out of date, the player will generate a new schedule before playing.

## Example Schedule
The following shows an example start for an hourly scheduling block. The base video here is `some_cartoon_V1-003.mp4` and it will play for 440 seconds before 3 commercials will come on. Then, `some_cartoon_V1-003.mp4` will be started where it left off and play for 440 seconds, before another commercial break will start.

```
    [
    {
        "path": "catalog/mystation_catalog/cartoon/some_cartoon_V1-0003.mp4",
        "start": 0,
        "duration": 440.3
    },
    {
        "path": "catalog/mystation_catalog/commercial/comx00022985.mp4",
        "start": 0,
        "duration": 30.76
    },
    {
        "path": "catalog/mystation_catalog/bump/com00096765.mp4",
        "start": 0,
        "duration": 20.72
    },
    {
        "path": "catalog/mystation_catalog/bump/com00077020.mp4",
        "start": 0,
        "duration": 20.17
    },
    {
        "path": "catalog/mystation_catalog/cartoon/some_cartoon_V1-0003.mp4",
        "start": 440.3,
        "duration": 440.3
    },
    {
        "path": "catalog/mystation_catalog/bump/com00057040.mp4",
        "start": 0,
        "duration": 23.6
    },
...
```
## Adding Content

*NOTE:* The catalog is not rebuilt from the content directory each time you run `station_42.py` since it can take a long time on large collections. If you update your content, you will need to rebuild the catalog using `station_42.py` with th `--rebuild_catalog` option specified. This will cause the program to ignore the catalog file on disk and construct a new catalog.

`python3 station_42.py --rebuild_catalog`

## Next Steps

* [5: Watch TV](https://github.com/shane-mason/FieldStation42/wiki/5:-Watch-TV)
