
# Catalogs & Schedules

---

**NOTE:** The wiki documentation is deprecated and quickly becoming out of date. Please visit [fieldstation42.com](https://fieldstation42.com/) for complete documentation.

---

FieldStation42 generates and plays schedules just like traditional TV. Before you can build a schedule though, FS42 needs to know what videos are available by building a catalog by by scanning the station's `content_dir` and mapping files to tags in the configuration. Schedules are built from each station's catalog.

## 1. Build the Catalog
After configuring your stations, build the catalog. Always activate the virtual environment first:

```bash
source env/bin/activate
```

Then build the catalog with:

```bash
python3 station_42.py --rebuild_catalog
```

Or use the short option:

```bash
python3 station_42.py -r
```

### Using the Web GUI
You can also use the web interface to build, view and manage catalogs. Just run FieldStation42 with the `--server` option to start the web server:
```
python3 station_42.py --server
```
and then visit `http://localhost:4242/` in your web browser (replace localhost with the IP address if FS42 is running on a different machine than the web browser.

<img width="600" height="398" alt="Screenshot 2025-08-02 at 22-50-54 Catalog - FieldStation42" src="https://github.com/user-attachments/assets/b6831eb1-67fe-4b54-b424-388aa8106288" />

The web GUI will let you rebuild selected catalogs, as well as view catalog summary information and entries.

## 2. Generate Schedules

<img width="200" height="200" alt="fs42_brb" src="https://github.com/user-attachments/assets/196343a0-5727-4879-8a87-f3895da46009" />

Channels need schedules to run, and that's where FieldStation42's 'LiquidScheduler' comes into play.


### Flexible, Fluid Scheduling
LiquidScheduler gives you full control over schedule increments using the `schedule_increment=N` setting (N = minutes). Schedules will always end on these increments. For example:
- Traditional networks use 30-minute blocks (shows are 30, 60, 90, or 120 minutes, etc.)
- Movie channels may use 5-minute increments
- Some channels may have no buffering, breaks, or station IDs at all


### Schedule Management Commands
The main tool for managing schedules is `station_42.py`. (Remember to activate the virtual environment first!)

- **Show schedule start/end times:**
  ```bash
  python3 station_42.py -s
  # or
  python3 station_42.py --schedule
  ```

- **Add one day to the schedule:**
  ```bash
  python3 station_42.py -d
  # or
  python3 station_42.py --add_day
  ```

- **Add one week to the schedule:**
  ```bash
  python3 station_42.py -w
  # or
  python3 station_42.py --add_week
  ```
- **Add one monoth to the schedule:**
  ```bash
  python3 station_42.py -m
  # or
  python3 station_42.py --add_month
  ```

- **Delete all schedules:**
  ```bash
  python3 station_42.py -x
  # or
  python3 station_42.py --delete_schedules
  ```

Each command loads the station's catalog and configuration hints to build or update the schedule, which is then written to the system database.

### Using the Web GUI
You can also use the web interface to build, view and manage catalogs. Use the same method as described above to login to the web interface.

<img width="600" height="398" alt="Screenshot 2025-08-02 at 22-54-25 Schedule - FieldStation42" src="https://github.com/user-attachments/assets/71647206-9e11-448e-bb1d-f098e0f0e05d" />

The schedule page will let you reset schedule, add time and view schedules.

## Updating Content

> **Note:** The catalog is not rebuilt automatically every time you run `station_42.py` (to save time on large collections). If you add or update content, rebuild the catalog with:
>
> ```bash
> python3 station_42.py --rebuild_catalog
> ```


## Next Steps

- [5: Watch TV](https://github.com/shane-mason/FieldStation42/wiki/5:-Watch-TV)
