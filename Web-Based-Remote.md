# 🌐 Web-Based Remote Control

---

**NOTE:** The wiki documentation is deprecated and quickly becoming out of date. Please visit [fieldstation42.com](https://fieldstation42.com/) for complete documentation.

---

FieldStation42 includes a web-based remote you can use from any desktop or mobile browser on your network. This is included in the FS42 web based GUI. It is only available while `field_player.py` is running, it is not available when running the server from station_42.py.



---

## 📱 Using the Remote Interface

1. Make sure your device is on the same network as FieldStation42.
2. Find the IP address of your FieldStation42 host (e.g., `192.168.50.77`).
3. Open your browser and go to `http://192.168.50.77:4242`

This will take you to the main web interface for FS42, just select 'Remote' from the menu to open the remote interface. You can also get there directly by navigating to `http://192.168.50.77:4242/remote`

You should see a screen like this:

<img width="600" height="398" alt="Screenshot 2025-08-03 at 07-56-48 Remote Control - FieldStation42" src="https://github.com/user-attachments/assets/f34ebf88-956f-42bd-96f7-254413e88849" />


- Supports channels up to 999
- `Stop` button to shut down FieldStation42
- `Volume+`, `Volume-` and `Mute` buttons to control sound (should work on most Linux systems, including WSL if you install alsamixer)
- `Guide` button auto-navigates to guide channel (if you have one configured)
- `Info` button toggles the 'Now Playing' to show system information like CPU load, memory usage and even CPU temperature if available.
- `Exit` button to return to the main UI

---

