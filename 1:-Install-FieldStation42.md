## Step 0: Install Linux
FieldStation42 will run on any Linux install, including Raspberry Pi and Windows Linux Subsystem. Update your system to the latest version and:

* Ensure MPV is installed and operational - FieldStation42 uses MPV for movie playback. After installing, test that your configuration can play video files from the command line.
    * `sudo apt-get install mpv`
* Ensure Python 3 is installed and up-to-date - FieldStation42 is written in Python and requires version 10 or greater to run.
    * `sudo apt-get install python3`
* Ensure all Python 3 dependencies are installed and up-to-date - this is especially important on Raspian Lite
    * `sudo apt-get install python3-pip`
    * `sudo apt-get install python3-venv`

### Note on Raspberry Pi
If you are using a Raspberry Pi, ensure you are using the latest version of Raspian desktop - a fresh install will work best.

## Step 1: Clone the Repo
Clone the repo from github using the standard git command:

```
git clone https://github.com/shane-mason/FieldStation42
```
 
or, if you have github client installed:

```
gh repo clone shane-mason/FieldStation42
```

This will create a folder named `FieldStation42` with the base contents of the repository.

This is the working folder for your installation - all commands should be run from inside this folder and all file paths in station configuration files are relative from this location.

FieldStation42 is growing fast, so there will be new features added frequently. To keep up with latest updates, make a backup of your working folder and pull changes from the repository. To pull changes, go to the top level of the repository and issue:

```
git pull
```

## Step 2: Run the install script
From the `FieldStation42` folder, run the following command:

```
bash install.sh
```

This will install a python virtual environment (required on Raspian), install python dependencies and create runtime and catalog folders. 

The python virtual environment is required with Raspberry Pi OS because it uses a managed python install. You will need to activate this environment before running FieldStation42 (as described in the next sections). Note: In some reported cases, python doesn't create the scripts needed to activate the virtual environment runtime. If the installer detects this, it will print out the following error:

```
Virtual environment does not contain activate script - this is an error
Ensure that python3-venv is installed and run the installer again.
```

This could be common on Raspian Lite installs, so if you see this error, check that all python dependencies have been installed in Step 0 above. Generally, if all dependencies are installed, the error above will be resolved by running the installer again.

The newly created catalog folder can be used to store channel content and the runtime folder is used by the program to store schedules and media.

## Notes on Using the Virtual Environment
Raspberry Pi has a managed Python installation which requires the use of virtual environments to install Python dependencies. You will need to always activate the virtual environment in your shell before running any FieldStation42 commands. The process for activating it is very simple, just issue the following in your terminal from the repo folder before starting fs42:

```
source env/bin/activate
```
or 

```
. env/bin/activate
```

Both commands tell the shell to adjust paths to use your environment for running python.

If you only use your system for fs42, you can always add this to your `.bashrc` file so that its activated automatically every time you login:

```
. ~/FieldStation42/env/bin/activate
```

where `~/FieldStation42/env/bin/activate` is the path to your activate script.

## Next Steps:
Now that you have the system installed, the next steps will be to:

* [2: Add station content](https://github.com/shane-mason/FieldStation42/wiki/2:-Add-Station-Content)
* [3: Configure stations](https://github.com/shane-mason/FieldStation42/wiki/3:-Configure-Stations)
* [4: Generate schedules](https://github.com/shane-mason/FieldStation42/wiki/4:-Generate-Schedules)
* [5: Watch TV](https://github.com/shane-mason/FieldStation42/wiki/5:-Watch-TV)
