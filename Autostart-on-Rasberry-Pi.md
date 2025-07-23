xterm -bg black -fg green -hold -e "python3 field_player.py; bash" &
xterm -bg blue -fg white -hold -e "uvicorn fs42.remote.server:app --host 0.0.0.0; bash" &
sleep 30

# 🚀 Autostart FieldStation42 on Raspberry Pi

There are several ways to auto-start programs on the Raspberry Pi. This guide covers the most user-friendly method: using the desktop environment's autostart folder.

---

## 1. Create an Autostart Entry

Open a terminal and create a desktop entry using your favorite editor (here we use nano):

```bash
sudo nano /etc/xdg/autostart/fieldstation42.desktop
```

Paste the following content:

```ini
[Desktop Entry]
Name=FieldStation42
Exec=/usr/bin/bash /path/to/repo/FieldStation42/fs42/hot_start.sh
```

Replace `/path/to/repo/` with the actual path to your FieldStation42 repository. By default, `hot_start.sh` expects the repo at `/home/username/FieldStation42`. If your repo is elsewhere, edit `hot_start.sh` to match.

To save in nano: press `Ctrl+O`, then `Enter`. To exit: press `Ctrl+X`.

---

## 2. Cable Box Configuration (Optional)

If you're using the cable box setup, your `hot_start.sh` might look like this:

```bash
#!/usr/bin/bash
cd ~/FieldStation42
. env/bin/activate
python3 field_player.py 1>/dev/null 2>/dev/null & disown
python3 fs42/pi/cable_box.py 1>/dev/null 2>/dev/null & disown
```

---

## 3. View Output in XTerm (Optional)

If you want to see output and debug, use this version:

```bash
#!/usr/bin/bash
cd ~/FieldStation42
. env/bin/activate
xterm -bg black -fg yellow -hold -e "python3 fs42/pi/cable_box.py; bash" &
xterm -bg black -fg green -hold -e "python3 field_player.py; bash" &
```
This opens two xterm windows that stay open even if the scripts exit.

---

## 4. Run All Services (OSD & Remote Control)

To autostart everything, including OSD and the remote control webapp:

```bash
xterm -bg black -fg yellow -hold -e "python3 fs42/pi/cable_box.py; bash" &
xterm -bg black -fg green -hold -e "python3 field_player.py; bash" &
xterm -bg blue -fg white -hold -e "uvicorn fs42.remote.server:app --host 0.0.0.0; bash" &
sleep 30
DISPLAY=:0 python3 fs42/osd/main.py 1>/dev/null 2>/dev/null & disown
```

---

> **Tip:** You can further customize your startup scripts to match your setup and preferences. For more advanced options, see the FieldStation42 documentation.

