FieldStation42 uses folder structures to simplify grouping content together and doesn't require any specific metadata to be attached to the media files. In the standard configuration, content is stored in the `catalog` directory created by the install script, with each channel having its own folder inside of `catalog/`. 

As an example, if you are going to have a station named `station1`, then you would create a folder with a name like `catalog/station1` for the new channel content. 

Inside of the channel content folder (`catalog/channel1` in this case) is where you will create folders for this stations content.

![folders0](https://github.com/user-attachments/assets/14828d76-97d1-4d85-ab5d-e1bf05995611)

## Channel Content Structure

FieldStation42 uses a directory (folder) structure to tag content per station and will scan the content directory and build a catalog based on movie files found in the station directories.

![folders1](https://github.com/user-attachments/assets/887ac22c-9ea7-4b7d-9c17-cebd7f6e39bd)


FieldStation42 attempts to be as flexible as possible and doesn't force any particular folder names - the names of your folders are completely up to you. Channel configuration will use the folder names as 'tags' to schedule based on the channel configuration. From the example above, station2 may have different tags than station1.

![folders2](https://github.com/user-attachments/assets/6c98cbe3-b9ea-442a-9592-9615326c7f91)

## About bumps and commercials
FieldStation42 uses bumps and commercials to pad timing in the schedule and to make the simulation realistic. Generally, you will want to fill these directories with a variety of videos from 2 to 60 seconds long so that the station is able to make accurate schedules. Bumps are equivalent to station promos and messages like "You're watching Indie 42" and "We'll be right back after a word from our sponsor" type of content. There are options to disable commercials and even bumps described in the configuration section.

## Sub-Folders

### Sub-Folders in content directories
When content directories contain sub-folders, they will be scanned for media and added to the tag's content. Movie files in these directories will be treated like content from the main directory. This feature is useful for mixing in seasonal or holiday content as well as for combining content from multiple sources.

### Sub-Folders as content hints
Sub-folders under the top-level directory can be used to restrict content to certain times if they have specific names.

#### Monthly based scheduling hints
Sub-folders with the name of a month will only be played in slots falling in that month. The names need to be fully spelled out (October, not Oct).

#### Quarterly scheduling hints
Sub-folders with the name of a quarter will only be played during that quarter of the year. Q1 is the first 3 months, Q2 is the second 3 months and so on. Valid quarter names are Q1, Q2, Q3 and Q4.

#### Date range scheduling hints
Content in sub-folders with a name that makes a date range will only be played between those dates. This works across year boundary. Some examples include:
* Sub-folder with name `December 1 - December 25` would only be played between the first day of December through the 25th day of December.
* Sub-folder with name `November 15 - April 10` would only be played between November 15 through April 19th.

#### Time of day scheduling hints
Content in sub-folders with time of day as the name will only be scheduled for that time of day. This is especially useful for commercials and bumps - you wouldn't want a beer commercial during Saturday morning cartoons! This only effects sub-folder and will not effect top level folders with the same names.

* `morning` - content will only be scheduled from 6am to 10am
* `daytime` - content will only be scheduled from 10am to 5pm
* `prime` - content will only be scheduled from 5pm to 11pm
* `late` - content will only be scheduled from 11pm to 2am
* `overnight` - content will only be scheduled from 2am and 6am

If you want to change the times or even the names and granularity of the day parts used, you'll find them in `conf/main_config.json`- but be aware that these are set at the program level and will apply to all channels.

### Bump Folder - pre & post break hints
Content in the bump folder use all of the same time hints described above, but also have two special sub-folders to make station breaks more accurate.

* `pre` - clips in this sub-folder (if present) will always be chosen for the first clip in a commercial break
* `post` - clips in this sub-folder (if present) will always be selected for the last clip in a commercials break

If the `pre` or `post` sub-folders are not present in the bumps folder, regular bump content will be used in its place.

## Content format and durations
The program expects content in the following formats:
* mp4 
* mpg 
* mpeg 
* avi 
* mov
* mkv

FieldStation42 uses one-hour show blocks by default - which can be made up of:
* One show that is over 30 minutes but under 60 minutes
* Two shows that are under 30 minutes each

The scheduler will pad time by cutting commercials into the episodes so they hit the 60 minute duration.

Clip shows are another one hour block type. Instead of being made by cutting commercials into a main episode, they are made by stitching short clips together with commercials in between. These are useful for situations where you don't want a commercial cut into the middle of a segment (like in a music video or sketch comedy) or when you don't have full episodes but still want parts of the show to play. Clip shows should be in their own folders.

Feature length blocks of up to 2 hours are supported in folders listed in the `two_hour` configuration for each station. Do not mix one hour block content in folders with content over one hour. 

## Commercials & Bumps
To pad shows correctly so they start and end on the hour and half-hour, FieldStation42 works best if you have a variety of commercials and bumps. Commercials are typically 15 to 60 seconds. Bumps are things like station identifications and can range anywhere from a second to a minute. The scheduler will try hard to pad video playtime to be accurate on time boundaries, but without a variety of content in the commercial and bump folders, there may be short gaps at the hour boundary during playback. 

### What if my content is on a different disk?
In many cases, it wont make sense to put content directly in the catalog folder due to disk space issues. In these cases, one approach is to use symbolic links to make it look like the content is in that directory:

`ln -s /path/to/the/content/channel1 catalog/channel1`

Another approach is to specify the path in the station configuration - but remember that the program assumes all paths are relative to the top-level of the repo checkout.

### Adding New Content

The catalog is not rebuilt from the content directory each time you run `station_42.py` since it can take a long time on large collections. If you update your content, you will need to rebuild the catalog using `station_42.py` with th `--rebuild_catalog` option specified. This will cause the program to ignore the catalog file on disk and construct a new catalog.

`python3 station_42.py --rebuild_catalog`

## Next Steps
* [3: Configure stations](https://github.com/shane-mason/FieldStation42/wiki/3:-Configure-Stations)
* [4: Generate schedules](https://github.com/shane-mason/FieldStation42/wiki/4:-Generate-Schedules)
* [5: Watch TV](https://github.com/shane-mason/FieldStation42/wiki/5:-Watch-TV)