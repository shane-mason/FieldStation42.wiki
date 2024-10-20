## Step 0: Install Linux
FieldStation42 will run on any Linux install, including Raspberry Pi and Windows Linux Subsystem. Update your system to the latest version and:

* Ensure MPV is installed and operational - FieldStation42 uses MPV for movie playback
    * `sudo apt-get install mpv`
* Ensure Python 3 is installed and up-to-date - FieldStation42 is written in python and needs this to run at all
    * `sudo apt-get install python3`

### Note on Raspberry Pi
If you are using a Raspberry Pi, ensure you are using the latest version of Raspian desktop - a fresh install will work best.

## Step 1: Clone the Repo
Clone the repo from github using the standard git command:

`git clone https://github.com/shane-mason/FieldStation42`
 
or, if you have github client installed:

`gh repo clone shane-mason/FieldStation42`

This will create a folder named `FieldStation42` with the following files inside:

`LICENSE  README.md  confs  docs field_player.py  fs42/  install.sh  station_42.py  ux.py`

This is the working folder for your installation - all commands should be run from inside this folder and all file paths in station configuration files are relative from this location.

FieldStation42 is growing fast, so there will be new features added frequently. To keep up with latest updates, make a backup of your working folder and pull changes from the repository. To pull changes, go to the top level of the repository and issue:

`git pull`

## Step 2: Run the install script
From the `FieldStation42` folder, run the following command:

`bash install.sh`

This will install python dependencies and create runtime and catalog folders, so that now the folder will look like:

`LICENSE  README.md  catalog  confs  docs  env  field_player.py  fs42  install.sh  runtime  station_42.py  ux.py`

The newly created catalog folder can be used to store channel content and the runtime folder is used by the program to store schedules.

## Next Steps:
Now that you have the system installed, the next steps will be to:

* [2: Add station content](https://github.com/shane-mason/FieldStation42/wiki/2:-Add-Station-Content)
* [3: Configure stations](https://github.com/shane-mason/FieldStation42/wiki/3:-Configure-Stations)
* [4: Generate schedules](https://github.com/shane-mason/FieldStation42/wiki/4:-Generate-Schedules)
* [5: Watch TV](https://github.com/shane-mason/FieldStation42/wiki/5:-Watch-TV)
