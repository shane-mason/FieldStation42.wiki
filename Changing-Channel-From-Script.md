FieldStation42 provides a very simple mechanism to allow external scripts and programs to make requests to change the channel. While playing, field_player monitors `runtime/channel.socket` for JSON formatted commands. This is a plain text file, so you can use a text editor to directly enter text or you can write to it directly from a program or script.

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

# Why use plain text file? Why not a web service or real Unix sockets?

There are some drawbacks to using plain text files for inter-process communication, most notably that there isn't anything preventing read-during-write. If a read is performed on a partial file that is in the process of being written, it could cause an error condition. This is unlikely to happen and I've tried to make the field_player robust to that.

This problem is solved with IPC mechanisms like Unix sockets and web requests, but I opted for simplicity here because the group of makers that have been working with FieldStation42 come from a broad array of background and I wanted it to be as simple as possible. Since it is a TV simulator, the impacts from the risk are very low. It would be very simple to integrate another IPC mechanism in place, so if you have a use case, post a feature request under the `Issues` tab above.