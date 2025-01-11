Channels need schedules to run, and that's where FieldStation42s new 'LiquidScheduler` comes into play.

## Flexible, Fluid Scheduling
Up to now, FS42 has supported a very naive notion of scheduling: that most shows are 30 minutes, 1 hour or 2 hours in duration. This works perfectly well for traditional broadcast networks, but does not expand to the concepts of cable television with a broader array of network types. 

Liquid Scheduler allows full controls over scheduler increments by introducing the configuration concept of `schedule_increment=N` where N is the number of minutes in duration. Meaning, schedules will be generated to always end on those increments. For example, traditional networks tend to use 30 minute blocks, meaning most shows are 30, 60, 90 or 120 minutes in length, but may occasionally go to longer, but always tend to end on an even increment of 30 minutes. A movie channel may only have 5 minute increments with a few short bumps in between. Other channels may have no buffering, breaks or station identifications at all.


### Generating A Schedule
The main tool for interacting with schedules is `station_42.py` - remember to activate the env first with:

```
source env/bin/activate
```

Print the start and end times for schedules for each station with the `-s` or `--schedule` option
```
python3 station_42.py -s
```

Add one day to the schedule with the `-d` or `--day` options
```
python3 station_42 -d
```

Add one week to the schedule with the `-w` or `--week` options
```
python3 station_42 -w
```

Delete all schedules with the `-x` or `--delete_schedules` options
```
python3 station_42.py -x
```

This process will load each stations catalog and the hints provides in the configuration files to build the schedule, which will be written to a binary file in the station's configured `runtime_dir`

## Updating Content

*NOTE:* The catalog is not rebuilt from the content directory each time you run `station_42.py` since it can take a long time on large collections. If you update your content, you will need to rebuild the catalog using `station_42.py` with th `--rebuild_catalog` option specified. This will cause the program to ignore the catalog file on disk and construct a new catalog.

`python3 station_42.py --rebuild_catalog`

## Next Steps

* [5: Watch TV](https://github.com/shane-mason/FieldStation42/wiki/5:-Watch-TV)
