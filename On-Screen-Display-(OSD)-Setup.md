FieldStation42 has a feature that enables you to display the channel number and channel name on channel change. Currently, this needs to be started and ran separately, but future versions will have this integrated with the `field_player` startup.

To run the OSD service, change to the the FielStation42 repo, activate your virtual environment and run the following command:

```
DISPLAY=:0 python3 fs42/osd/main.py
```

This will start the OSD service and will update when you change channels.

## Configuration

The OSD service is highly configurable, including location, font properties and layout options. The default configuration is located in the FieldStation42 repository at `osd/osd.json`:

```
[
  {
    "halign": "LEFT",
    "valign": "TOP",
    "font_size": 40,
    "text_color": [ 0, 255, 0, 200 ],
    "format_text": "{channel_number} - {network_name}"
  }
]
```

Other examples are included in `osd/examples`. 

## Startup Configuration
You can easily configure the OSD service to start on boot by adding a line to `hot_start.sh` and following the process [described here](https://github.com/shane-mason/FieldStation42/wiki/Autostart-on-Rasberry-Pi).

Add the following line to your startup:

```
DISPLAY=:0 python3 fs42/osd/main.py 1>/dev/null 2>/dev/null & disown
```

Note: If you can start it from the command line, but adding it to `hot_start.sh` doesn't seem to work, you can add a short sleep before startup and it should work fine.

```
#start the field player and then sleep
sleep 30
DISPLAY=:0 python3 fs42/osd/main.py 1>/dev/null 2>/dev/null & disown
```