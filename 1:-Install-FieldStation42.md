---

**NOTE:** The wiki documentation is deprecated and quickly becoming out of date. Please visit [fieldstation42.com](https://fieldstation42.com/) for complete documentation.

---

<img width="282" height="370" alt="fs42_thumbsup" src="https://github.com/user-attachments/assets/8fd30b09-d9a2-4c31-a08d-f7b815ae43a2" />

## Step 0: Prepare Your System

FieldStation42 runs on any modern Linux distribution, including Raspberry Pi OS and Windows Subsystem for Linux (WSL). Before proceeding, update your system and ensure the following dependencies are installed:

- **MPV** (for video playback):
  ```bash
  sudo apt-get install mpv
  ```
  After installing, test that you can play video files from the command line.

- **Python 3.10 or newer** (FieldStation42 requires Python 3.10+):
  ```bash
  sudo apt-get install python3
  ```

- **Python 3 dependencies** (especially important on Raspberry Pi OS Lite):
  ```bash
  sudo apt-get install python3-pip
  sudo apt-get install python3-venv
  ```

- **Ubuntu distributions** need to install Python's windowing toolkit `tkinter`
  ```bash
  sudo apt install python3-tk
  ```

> **Note for Raspberry Pi users:**
> Testing with the newest Pi OS (Trixie) is in progress, so for a seamless process, consider using the previous version (Bookworm). A fresh install is recommended. 

**Known issue on Trixie**: If you can hear sound but not see video, or the video appears frozen, put the following lines into `~/.config/mpv/mpv.conf` (you may need to create it):
```
vo=gpu
gpu-api=opengl
```

## Step 1: Clone the Repository

Clone the repository using one of the following commands:

```bash
git clone https://github.com/shane-mason/FieldStation42
```

Or, if you have the GitHub CLI installed:

```bash
gh repo clone shane-mason/FieldStation42
```

This will create a folder named `FieldStation42` containing the project files. All commands should be run from inside this folder. File paths in configuration files are relative to this location.

To keep up with updates, back up your working folder and pull the latest changes regularly:

```bash
git pull
```


## Step 2: Run the Install Script

From inside the `FieldStation42` folder, run:

```bash
bash install.sh
```

This script will:
- Create a Python virtual environment (required, especially on Raspberry Pi OS)
- Install Python dependencies
- Create `runtime` and `catalog` folders

> **Note:**
> If you see the error below, it usually means `python3-venv` is missing:
>
> ```
> Virtual environment does not contain activate script - this is an error
> Ensure that python3-venv is installed and run the installer again.
> ```
>
> Install any missing dependencies from Step 0, then re-run the installer.

The `catalog` folder is for your channel content. The `runtime` folder is used by the program to store schedules and media.


## Using the Virtual Environment

You must activate the virtual environment before running any FieldStation42 commands. From the repo folder, run:

```bash
source env/bin/activate
```
or
```bash
. env/bin/activate
```

Both commands will configure your shell to use the correct Python environment.

If you use your system primarily for FieldStation42, you can add this line to your `.bashrc` to activate the environment automatically on login:

```bash
. ~/FieldStation42/env/bin/activate
```

Replace the path above if your installation is in a different location.


## Next Steps

Once installed, continue with:

- [2: Add station content](https://github.com/shane-mason/FieldStation42/wiki/2:-Add-Station-Content)
- [3: Configure stations](https://github.com/shane-mason/FieldStation42/wiki/3:-Configure-Stations)
- [4: Generate schedules](https://github.com/shane-mason/FieldStation42/wiki/4:-Generate-Schedules)
- [5: Watch TV](https://github.com/shane-mason/FieldStation42/wiki/5:-Watch-TV)
