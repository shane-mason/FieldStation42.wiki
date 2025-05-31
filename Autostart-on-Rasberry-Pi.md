There are multiple ways to auto-start programs on the Raspberry Pi - in this tutorial we will focus on a single method using the desktop environment auto-start. We'll do this by creating an entry in the desktops autostart folder at `/etc/xdg/autostart/`

Create the desktop file using nano editor (you can use any editor you like)

`sudo nano /etc/xdg/autostart/fieldstation42.desktop`

and add the following content to the new file:

```ini
[Desktop Entry]
Name=FieldStation42
Exec=/usr/bin/bash /path/to/repo/FieldStation42/fs42/hot_start.sh
```

where `/path/to/repo/` is a valid path to where you cloned the repository. `hot_start.sh` expects that the repository is cloned into `/home/username/FieldStation42` - if this is not where your repo lives, you will need to edit `hot_start.sh` to point to your location.

To save the file, press `control-o` and then press enter. To exit nano, press `control-x`. 


## Cable Box Configuration

If you are using this with the cable box configuration, you would want hotstart.sh to look something like this:

```bash
#/usr/bin/bash

cd ~/FieldStation42
. env/bin/activate

python3 field_player.py 1>/dev/null 2>/dev/null & disown
python3 fs42/pi/cable_box.py 1>/dev/null 2>/dev/null & disown
```

If you want to be able to view output and see what's happening, this is what I use:

```bash
#/usr/bin/bash

cd ~/FieldStation42
. env/bin/activate

xterm -bg black -fg yellow -hold -e "python3 fs42/pi/cable_box.py; bash" &
xterm -bg black -fg green -hold -e "python3 field_player.py; bash" &
```
This will open 2 xterm windows that will run the scripts and stay open even if the the scripts close.

The following script will run all the services, including OSD and the remote control webapp.

```bash
xterm -bg black -fg yellow -hold -e "python3 fs42/pi/cable_box.py; bash" &
xterm -bg black -fg green -hold -e "python3 field_player.py; bash" &
xterm -bg blue -fg white -hold -e "uvicorn fs42.remote.server:app --host 0.0.0.0; bash" &
sleep 30
DISPLAY=:0 python3 fs42/osd/main.py 1>/dev/null 2>/dev/null & disown
```

