![fs42_logo](https://github.com/user-attachments/assets/979f6d4b-c7e3-4381-abfe-db2cd98d3de5)

## Running station_42.py

station_42.py is used to manage catalogs and channels. If you start it with no options or arguments, it will start with a clickable text-based user interface. This interface only covers basic features, the command line exposes the complete capabilities.

### (Re)Building Catalogs
To build or rebuild catalogs from your station configurations, run `station_42` with the `-r` or `--rebuild_catalogs` option. If you don't specify any network names, all catalogs will be (re)built:

```
python3 station_42.py --rebuild_catalog
```

If you specify one or more valid network names as defined in your station's configuration file. The following will rebuild the catalog for 3 stations: WarpTV, MovieTV and ClassiclTV

```
python3 station_42.py --rebuild_catalog WarpTV MovieTV ClassiclTV
```

Note: Rebuilding a catalog will also delete the schedules for that channel - you will need to add time to schedule after rebuilding.

## Other Helpful Catalog Arguments
FS42 offers several other helpful arguments for working with catalogs:

- `-p` or `--printcat` - this options will print the catalog for the specified station.
- `-c` or `--check_catalogs` - this option will run basic checks on the specified stations.


## Building Schedules
There are three different options for building schedules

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
python3 station_42.py --add_week WarpTV 
```

## Deleting Schedules
To delete schedules, use the `-x` or `--delete_schedules` option. If you don't specify any network names, all schedules will be deleted.

```
python3 station_42.py --delete_schedules
```

You can also specify network names to delete:

```
python3 station_42.py --delete_schedules WarpTV MovieTV ClassiclTV
```


## Scan Sequences
When you add new sequences to your configurations, you'll need to scan for them using the `-a` or `--scan_sequences` options. If you do not specify any network names, all networks will be scanned.

```
python3 station_42.py --scan_sequences
```

or you can specify one or more stations by network name:

```
python3 station_42.py --scan_sequences WarpTV Indie42
```

## Rebuilding Sequences
To restart all your sequences, you can use the `-q` or `--rebuild_sequences` option. Just like the other options above, if you don't specify a name, if will rebuild all sequences:

```
python3 station_42.py --rebuild_sequences
```
or you can specify network names to rebuild sequences for:

```
python3 station_42.py --rebuild_sequences WarpTV
```

## Other Helpful Scheduling Arguments
FS42 offers several other helpful arguments for working with schedule:

- `-u` or `--print_schedule` - this options will print the schedule for the specified station for the current day.
- `-s` or `--schedule` - this option will print a summary of schedule extents for each station