FieldStation42 uses folder structures to simplify grouping content together and doesn't require any specific metadata to be attached to the media files. In the standard configuration, content is stored in the `catalog` directory created by the install script, with each channel having its own folder inside of `catalog/`. 

As an example, if you are going to have a station named `channel1`, then you would create a folder with a name like `catalog/channel1` for the new channel content. Inside of the channel content folder (`catalog/channel1` in this case) is where you will create folders for this stations content.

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

As you add more channels, they will each have their own sub-folders with their own content.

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
    * channel2
        * bumps
        * cartoon
        * commercials
        * daytime
        * late
        * documentary
        * primetime
        * music


### What if my content is on a different disk?
In many cases, it wont make sense to put content directly in the catalog folder due to disk space issues. In these cases, one approach is to use symbolic links to make it look like the content is in that directory:

`ln -s /path/to/the/content/channel1 catalog/channel1`

Another approach is to specify the path in the station configuration - but remember that the program assumes all paths are relative to the top-level of the repo.
