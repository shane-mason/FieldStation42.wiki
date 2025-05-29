As FieldStation42 has grown and expanded, it has become very powerful and flexible. While this gives a lot of flexibility, it also makes it a bit more complex. In this tutorial, we'll show you how to configure stations for the behavior you are looking for.

## Recipe 1: Traditional network television

In this example, we want to create a channel that works like traditional television networks. These types of stations have the following charactaristics:

* Schedules are rather rigid, almost always ending in 30 minute increments
* Shows have commercials and bumps interspersed through and between shows 

This is the default behavior of channels - but can be explicitly specified with the following configuration options:

```
  "network_type": "standard"
  "schedule_increment": 30,
  "break_strategy": "standard",
  "commercial_free": false,
```

* `network_type` determines options are "standard" "loop" and "guide" - if not specified it will default to standard.
* `schedule_increment` determines what end time will be scheduled for the show. If set to 30 minutes, shows will always end on the hour or half hour.
* `break_strategy` determines how breaks are scheduled. Setting this to standard means that commercials and bumps will be interspersed through the show, while setting it to 'end' would mean that they are only shown at the end of the feature.
* `commercial_free` determines if commercials or just bumps should be used to pad the time.

If you do not specify these values in your configuration file, the defaults shown above will be used.

## Recipe 2: Movie Channel or public broadcasting

In this scenario, no commercials are used and just a few bumps should be played between features. This is the way that movie channels and public broadcasting in the US works.

```
  "network_type": "standard"
  "schedule_increment": 5,
  "break_strategy": "end",
  "commercial_free": true,
```
Setting `schedule_increment` to `5` will cause shows to be padded to end in 5 minute increments (1:00, 1:05, 1:10 etc) (which will ensure that breaks between shows are always less than 5 minutes). Setting `break_strategy:` to `end` will cause all break to happen at the end of the show instead of being interspersed evenly. Finally, setting `commercial_free` to `true` ensures that only bumps will be used to pad times.

## Recipe 3: No Breaks

In this scenario, no commercials or bumps are played at all, like in networks like CPAN, public access stations etc. Setting schedule_increment to 0 will result in no breaks at all (regardless of the values of `break_strategy` and `commercial_free`).

```
  "network_type": "standard"
  "schedule_increment": 0
```

## Recipe 4: Looping Channels

In this scenario, the channel will loop over a set of content, playing each in order. This is similar to how community bulletin boards and informational channels work. 

```
"network_type": "loop"
```

Setting network type to loop will override any other values since loop channels do not have commercials or breaks of any kind.

To get started, copy `loop.json` from `confs/examples/` into `confs` 

`cp confs/examples/loop.json confs/`

The example configuration provides the minimum configuration to enable the guide channel with the default view.

```
{"station_conf" : {
    "network_name" : "MyLoop",
    "network_type" : "loop",
    "channel_number": 2,
    "runtime_dir" : "runtime/loop",
    "content_dir" : "catalog/loop",
    "catalog_path": "catalog/loop.bin",
    "schedule_path": "runtime/loop_schedule.bin"
}}
```

About `content_dir`: Files in this directory will be read into the catalog when you run `station_42.py` and will be played in alpha-numeric order. 

