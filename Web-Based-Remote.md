# 🌐 Web-Based Remote Control

FieldStation42 includes a web-based remote you can use from any desktop or mobile browser on your network. This user-contributed tool is now installed by default (existing users: run `install.sh` if you haven't recently to get all dependencies).

---

## 🚀 Starting the Remote Server

Activate your virtual environment (if not already active) and start the server:

```sh
. env/bin/activate
uvicorn fs42.remote.server:app --host 0.0.0.0 --port 8000
```

---

## 📱 Using the Remote Interface

1. Make sure your device is on the same network as FieldStation42.
2. Find the IP address of your FieldStation42 host (e.g., `192.168.50.77`).
3. Open your browser and go to:

```
http://192.168.50.77:8000
```

You should see a screen like this:

<img width="300" alt="remote" src="https://github.com/user-attachments/assets/449ffdc4-6bff-4e8d-88fa-25cda565d8f7" />

- See the current channel, station name, and playing video
- Channel up/down and direct tuning controls

---

## ⚡ Autostart on Boot

Add this to your `hot_start.sh` to run the remote server at startup:

```sh
#/usr/bin/bash
cd ~/FieldStation42
. env/bin/activate
python3 field_player.py 1>/dev/null 2>/dev/null & disown
python3 fs42/command_input.py 1>/dev/null 2>/dev/null & disown
uvicorn fs42.remote.server:app --host 0.0.0.0 --port 8000 1>/dev/null 2>/dev/null & disown
```

Or, to keep terminal windows open for debugging:

```sh
#/usr/bin/bash
cd ~/FieldStation42
. env/bin/activate
xterm -bg black -fg yellow -hold -e "python3 fs42/pi/cable_box.py; bash" &
xterm -bg black -fg green -hold -e "python3 field_player.py; bash" &
xterm -bg black -fg blue -hold -e "uvicorn fs42.remote.server:app --host 0.0.0.0; bash" &
```
