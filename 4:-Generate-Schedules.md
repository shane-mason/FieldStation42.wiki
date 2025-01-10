Channels need schedules to run, and that's where FieldStation42s new 'LiquidScheduler` comes into play.

## Flexible, Fluid Scheduling
Up to now, FS42 has supported a very naive notion of scheduling: that most shows are 30 minutes, 1 hour or 2 hours in duration. This works perfectly well for traditional broadcast networks, but does not expand to the concepts of cable television with a broader array of network types. 

Liquid Scheduler allows full controls over scheduler increments by introducing the configuration concept of `schedule_increment=N` where N is the number of minutes in duration. Meaning, schedules will be generated to always end on those increments. For example, traditional networks tend to use 30 minute blocks, meaning most shows are 30, 60, 90 or 120 minutes in length, but may occasionally go to longer, but always tend to end on an even increment of 30 minutes. A movie channel may only have 5 minute increments with a few short bumps in between. Other channels may have no buffering, breaks or station identifications at all.

### Generating A Schedule
The main tool for interacting with schedules is `station_42.py` -

```
wrongdog@liquid:~/FieldStation42$ python3 station_42.py --help
usage: station_42.py [-h] [-c] [-l LOGFILE] [-p PRINTCAT] [-r] [-w] [-m] [-d] [-s] [-t] [-u PRINT_SCHEDULE] [-x] [-v]

FieldStation42 Catalog and Liquid-Schedule Generation

options:
  -h, --help            show this help message and exit
  -c, --check_catalogs  Check catalogs, print report and exit.
  -l LOGFILE, --logfile LOGFILE
                        Set logging to use output file - will append each run
  -p PRINTCAT, --printcat PRINTCAT
                        Print the catalog for the specified network name and exit
  -r, --rebuild_catalog
                        Rebuild catalogs and schedules
  -w, --add_week        Add one week to all schedules
  -m, --add_month       Add one month to all schedules
  -d, --add_day         Add one day to all schedules
  -s, --schedule        Initialize and align schedules across all stations.
  -t, --schedule_summary
                        Summarize schedules across all stations
  -u PRINT_SCHEDULE, --print_schedule PRINT_SCHEDULE
                        Print network schedule for current day (for debugging)
  -x, --delete_schedules
                        Delete all schedules (but not catalogs)
  -v, --verbose         Set logging verbosity level to very chatty
```


python3 station_42.py -



`source env/bin/activate`

To build a schedule, run:

`python3 station_42.py -week`

This process will load each stations catalog and the hints provides in the configuration files to build the schedule, which will be written to a binary file in the station's configured `runtime_dir`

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
