FieldStation42 contains a very simple mechanism to allow external scripts and programs to make requests to change the channel. While playing, field_player monitors `runtime/channel.socket` for JSON formatted commands.

The following command would cause the player to attempt to change to channel 42. If channel 42 is configured, it will stay on the same channel.

```
{"command": "direct", "channel" : 42}
```

In this example, it will cause the player to tune up one channel:

```
{"command": "up", "channel": -1}
```

In this example, it will cause the player to tune down one channel:

```
{"command": "down", "channel": -1}
```

To incorporate this into your own script, just have it write JSON string out to that file. Here is an example in python:

```
import json

as_object = {"command": "direct", "channel": 42}
as_str = json.dumps(as_object)
with open('runtime/channel.socket', 'w') as fp:
    fp.write(as_str)
```


# Reading Player Status

The player also publishes its current status so that external scripts can monitor. Status is published as JSON onjects to `runtime/play_status.socket`.

In this example, the player is actively playing MyStation on channel 42

```
{"status": "playing", "network_name": "MyStation", "channel_number": 42, "timestamp": "2025-02-03T08:13:46.431558"}
```
In this example, the player in not playing:
```
{"status": "stopped", "network_name": "", "channel_number": -1, "timestamp": "2025-02-03T08:13:46.431558"}
```