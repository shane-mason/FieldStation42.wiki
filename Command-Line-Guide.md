![fs42_logo](https://github.com/user-attachments/assets/979f6d4b-c7e3-4381-abfe-db2cd98d3de5)

# 🖥️ Command-Line Guide for FieldStation42

The `station_42.py` script is your all-in-one tool for managing catalogs, channels, and schedules. Run it with no arguments for a simple text-based UI, or use the command line for full power and automation.

---

## 🚀 (Re)Building Catalogs

To build or rebuild catalogs from your station configurations:

```sh
python3 station_42.py --rebuild_catalog
```

To rebuild specific stations (by network name):
```sh
python3 station_42.py --rebuild_catalog WarpTV MovieTV ClassiclTV
```

> **Note:** Rebuilding a catalog deletes its schedules—you'll need to add time to the schedule after rebuilding.

### 📚 Other Helpful Catalog Arguments
- `-p` or `--printcat` — Print the catalog for the specified station
- `-c` or `--check_catalogs` — Run basic checks on the specified stations

---

## 📆 Building Schedules

There are three options for adding time to schedules:

| Short | Long         | Description                  |
|-------|--------------|------------------------------|
| -d    | --add_day    | Adds a day to schedule(s)    |
| -w    | --add_week   | Adds a week to schedule(s)   |
| -m    | --add_month  | Adds a month to schedule(s)  |

Update all schedules:
```sh
python3 station_42.py --add_day
```

Update specific stations:
```sh
python3 station_42.py --add_week WarpTV
```

---

## 🗑️ Deleting Schedules

Delete all schedules:
```sh
python3 station_42.py --delete_schedules
```

Delete schedules for specific stations:
```sh
python3 station_42.py --delete_schedules WarpTV MovieTV ClassiclTV
```

---

## 🔍 Scan Sequences

When you add new sequences, scan for them:
```sh
python3 station_42.py --scan_sequences
```

Or scan specific stations:
```sh
python3 station_42.py --scan_sequences WarpTV Indie42
```

---

## ♻️ Rebuilding Sequences

Restart all sequences:
```sh
python3 station_42.py --rebuild_sequences
```

Or rebuild for specific stations:
```sh
python3 station_42.py --rebuild_sequences WarpTV
```

---

## 🛠️ Other Helpful Scheduling Arguments
- `-u` or `--print_schedule` — Print the schedule for the specified station for the current day
- `-s` or `--schedule` — Print a summary of schedule extents for each station