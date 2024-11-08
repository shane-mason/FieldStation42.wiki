FieldStation42 uses folder structures to simplify grouping content together and doesn't require any specific metadata to be attached to the media files. In the standard configuration, content is stored in the `catalog` directory created by the install script, with each channel having its own folder inside of `catalog/`. 

As an example, if you are going to have a station named `channel1`, then you would create a folder with a name like `catalog/channel1` for the new channel content. Inside of the channel content folder (`catalog/channel1` in this case) is where you will create folders for this stations content.

## Channel Content Structure

FieldStation42 uses a directory (folder) structure to tag content per station and will scan the content directory and build a catalog based on movie files found in the directories. For example, a station's content folder may have the following sub-folders:
* catalog
    * channel1
        * bumps
        * cartoon
        * commercials
        * daytime
        * late
        * morning
        * primetime
        * sports

FieldStation42 attempts to be as flexible as possible and doesn't force any particular folder names - the names of your folders are completely up to you. Channel configuration will use the folder names as 'tags' to schedule based on the channel configuration.

## Multiple Channels

As you add more channels, they will each have their own sub-folders with their own content.

* catalog
    * channel1
        * bumps
        * cartoon
        * commercial
        * daytime
        * late
        * morning
        * primetime
        * movie
        * sports
    * channel2
        * bumps
        * cartoon
        * commercial
        * daytime
        * late
        * documentary
        * primetime
        * music

## Sub-Folders

### Sub-Folders in content directories
When content directories contain sub-folders, they will be scanned for media and added to the tag's content. Movie files in these directories will be treated like content from the main directory. This feature is useful for mixing in seasonal or holiday content as well as for combining content from multiple sources.

### Sub-Folders as content hints
Subfolders, when specially named, can be used to restrict content to certain times.

#### Monthly based scheduling hints
Sub-folders with the name of a month will only be played in slots falling in that month. The names need to be fully spelled out (October, not Oct).

#### Quarterly scheduling hints
Sub-folders with the name of a quarter will only be played during that quarter of the year. Q1 is the first 3 months, Q2 is the second 3 months and so on. Valid quarter names are Q1, Q2, Q3 and Q4.

#### Date range scheduling hints
Content in sub-folders with a date range and works across year boundary. Some examples include:
* Sub-folder with name `December 1 - December 25` would only be played between the first day of December through the 25th day of December.
* Sub-folder with name `November 15 - April 10` would only be played between November 15 through April 19th.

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