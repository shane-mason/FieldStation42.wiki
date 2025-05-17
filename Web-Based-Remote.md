FS42 includes a web-based remote control that can be used from a desktop web-browser or from your mobile phone if you are on the same network. This user contributed tool is installed by default now, though existing users may need to run `install.sh` to pick up dependencies if they haven't ran it recently.

To start the server, run the following commands (skip the first line if you have already activated the virtual environment)

```
. env/bin/activate
uvicorn fs42.remote.server:app --host 0.0.0.0 --port 8000
```

To use the remote control's interface, make sure you are connected to the same network as the FieldStation42 and know the IP address of the host machine. For the purpose of this example, let's assume the IP address is 192.168.50.77, then you would type the following into your browser's address bar:

```
http://192.168.50.77:8000
```

You should see the screen similar to the one below. This shows you the channel number and station name that is playing and the name of the currently playing video file. You can navigate channel up and down as well as direct tuning. 


<img width="300" alt="remote" src="https://github.com/user-attachments/assets/449ffdc4-6bff-4e8d-88fa-25cda565d8f7" />

You can add this to `hot_start.sh` to run at startup like this:

```
#/usr/bin/bash

cd ~/FieldStation42
. env/bin/activate

python3 field_player.py 1>/dev/null 2>/dev/null & disown
python3 fs42/command_input.py 1>/dev/null 2>/dev/null & disown
uvicorn fs42.remote.server:app --host 0.0.0.0 --port 8000 1>/dev/null 2>/dev/null & disown
```

or, to keep terminal windows open:

```
#/usr/bin/bash

cd ~/FieldStation42
. env/bin/activate

xterm -bg black -fg yellow -hold -e "python3 fs42/pi/cable_box.py; bash" &
xterm -bg black -fg green -hold -e "python3 field_player.py; bash" &
xterm -bg black -fg blue -hold -e "uvicorn fs42.remote.server:app --host 0.0.0.0; bash" &

```
