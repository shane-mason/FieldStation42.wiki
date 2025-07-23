
# Adding Station Content

FieldStation42 uses a simple folder structure to organize your media. No special metadata is required—just place your files in the right folders. By default, all content is stored in the `catalog` directory (created by the install script), with each channel having its own subfolder inside `catalog/`.

**Example:**
If you want a station named `station1`, create a folder:

```
catalog/station1
```

Inside this channel folder, you can create additional folders to organize the station's content as you like.

![folders0](https://github.com/user-attachments/assets/14828d76-97d1-4d85-ab5d-e1bf05995611)


## Channel Content Structure

FieldStation42 scans each channel's directory and builds a catalog from the video files it finds. The folder names you use become "tags" for scheduling and configuration, but you can name them however you like.

![folders1](https://github.com/user-attachments/assets/887ac22c-9ea7-4b7d-9c17-cebd7f6e39bd)



You have complete flexibility in naming your folders. Channel configuration uses these folder names as tags for scheduling. For example, `station2` can have different tags than `station1`.

![folders2](https://github.com/user-attachments/assets/6c98cbe3-b9ea-442a-9592-9615326c7f91)


## About Bumps and Commercials

FieldStation42 uses bumps and commercials to pad schedules and create a realistic TV experience. Fill these folders with a variety of short videos (2–60 seconds) for best results. Bumps are like station promos (e.g., "You're watching Indie 42" or "We'll be right back after a word from our sponsor"). You can disable commercials and bumps in the configuration if desired.


## Sub-Folders

### Sub-Folders in Content Directories
Sub-folders inside your content directories are also scanned for media. Files in these sub-folders are treated as part of the parent tag. This is useful for mixing in seasonal or holiday content, or combining content from multiple sources.

### Sub-Folders as Content Hints
Sub-folders with special names can be used to restrict when content is scheduled.


#### Monthly Scheduling Hints
Sub-folders named after a month (e.g., `October`) will only be played during that month. Use the full month name.

#### Quarterly Scheduling Hints
Sub-folders named `Q1`, `Q2`, `Q3`, or `Q4` will only be played during the corresponding quarter of the year.

#### Date Range Scheduling Hints
Sub-folders named as a date range will only be played between those dates (even across year boundaries):
- `December 1 - December 25`: played from Dec 1 to Dec 25
- `November 15 - April 10`: played from Nov 15 to Apr 10

#### Time of Day Scheduling Hints
Sub-folders named for a time of day will only be scheduled during those hours. This is especially useful for commercials and bumps (e.g., no beer commercials during Saturday morning cartoons!).

- `morning`: 6am–10am
- `daytime`: 10am–5pm
- `prime`: 5pm–11pm
- `late`: 11pm–2am
- `overnight`: 2am–6am

To change these times or names, edit `conf/main_config.json`. These settings apply to all channels.


### Bump Folder: Pre & Post Break Hints
The bump folder supports all the time hints above, plus two special sub-folders:

- `pre`: clips here (if present) are always chosen as the first clip in a commercial break
- `post`: clips here (if present) are always chosen as the last clip in a commercial break

If `pre` or `post` are missing, regular bump content is used instead.


## Content Formats and Durations

Supported video formats:
- mp4
- mpg
- mpeg
- avi
- mov
- mkv

FieldStation42 uses one-hour show blocks by default. These can be:
- One show (over 30 minutes, under 60 minutes)
- Two shows (each under 30 minutes)

The scheduler pads time by inserting commercials so each block hits exactly 60 minutes.

**Clip shows** are another one-hour block type, made by stitching short clips together with commercials in between. These are useful for music videos, sketch comedy, or when you don't have full episodes. Place clip shows in their own folders.



## Commercials & Bumps

To keep shows starting and ending on the hour and half-hour, provide a variety of commercials (15–60 seconds) and bumps (1–60 seconds). The scheduler will do its best to pad playtime, but without enough variety, you may see short gaps at the hour boundary.


### What if My Content Is on a Different Disk?

If you don't want to store content directly in the `catalog` folder (e.g., due to disk space), you can use symbolic links:

```bash
ln -s /path/to/the/content/channel1 catalog/channel1
```

Alternatively, specify the path in the station configuration—but remember, all paths are relative to the top level of the repo.


### Adding New Content

The catalog is not rebuilt automatically every time you run `station_42.py` (to save time on large collections). If you add or update content, rebuild the catalog with:

```bash
python3 station_42.py --rebuild_catalog
```


## Next Steps

- [3: Configure stations](https://github.com/shane-mason/FieldStation42/wiki/3:-Configure-Stations)
- [4: Generate schedules](https://github.com/shane-mason/FieldStation42/wiki/4:-Generate-Schedules)
- [5: Watch TV](https://github.com/shane-mason/FieldStation42/wiki/5:-Watch-TV)