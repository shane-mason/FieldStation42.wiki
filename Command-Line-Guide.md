![fs42_logo](https://github.com/user-attachments/assets/979f6d4b-c7e3-4381-abfe-db2cd98d3de5)

## Running station_42.py

### (Re)Building Catalogs
To build or rebuild catalogs from your station configurations, run `station_42` with the `-r` or `--rebuild_catalogs` option. If you don't specify any network names, all catalogs will be (re)built:

```
python3 station_42.py --rebuild_catalogs
```

If you specify one or more valid network names as defined in your station's configuration file. The following will rebuild the catalog for 3 stations: WarpTV, MovieTV and ClassiclTV

```
python3 station_42.py --rebuild_catalogs WarpTV MovieTV ClassiclTV
```

### Building Schedules
There are three different options for building scedules

- `-d` or `--add_day`  : adds a day to the schedule(s)
- `-w` or `--add_week` : adds a week to the schedule(s)
- `-m` or `--add_month`: adds a month to the schedule(s)

| Short| Long        | Description                 |
| ---- | ----------- | --------------------------- |
| -d   | --add_day   | Adds a day to schedule(s)   |
| -w   | --add_week  | Adds a week to schedule(s)  |
| -m   | --add_month | Adds a month to schedule(s) |

If you do not specify any network names, all schedules will be updated. 

```
python3 station_42.py --add_day
```

You can also choose one or more specific stations by network name to update:

```
python3 station_42.py --add_day WarpTV 
```

### Deleting Schedules
To delete schedules, use the `-x` or `--delete_schedules` option. If you don't specify any network names, all schedules will be deleted.

```
python3 station_42.py --delete_schedules
```

You can also specify network names to delete:

```
python3 station_42.py --delete_schedules WarpTV MovieTV ClassiclTV
```

