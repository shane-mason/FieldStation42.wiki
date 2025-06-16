FieldStation42 supports playing series in a sequence, based on the alpha-numeric ordering of the video files on disk. Sequences are named, so that you can have multiple sequences from the same series or show. Sequences are declared in time slots in your station's configuration file, like so:

```json
"21": {"tags" : "my_show", "sequence": "my_sequence"},
```

In this example, we have declared that the videos in `my_show` folder are a series made up of episodes that are in alpha-numeric order on disk. Only files that are considered part of the series should be included in this folder. The folder `my_show` will be read recursively to build out the sequence episode list.

The sequence is named `my_sequence` - and this is important because it will be used to build the unique key for the sequence, which is `<TAG>-<SEQUENCE_NAME>`, or in this case `my_show-my_sequence`. This means that sequence key increments separately from each other, allowing for a variety of use cases described below. 

You can choose any name you want for the sequence, `my_sequence`, `prime` and `daily` are used as examples here, but there is nothing special about those names. Remember, since the sequence key is `<TAG>-<SEQUENCE_NAME>`, the following would increment separately, even though the sequence name `my_sequence` is the same:

```json
"21": {"tags" : "my_show", "sequence": "my_sequence"},
"21": {"tags" : "another_show", "sequence": "my_sequence"},
```

After you have added sequences to your configuration file, you have need to scan for them:

```
python3 station_42.py --scan_sequences
```

If you want to rebuild sequences from scratch (delete existing ones and rescan):

```
python3 station_42.py --rebuild_sequences
```

Note: If you are using an older version of the catalog, this will likely fail and you will need to rebuild your catalogs to use this feature.

## Sequence Use Cases:

This section covers example use cases and basic features.

### Can be tied to a single time slot of the week
Handle use cases like prime time, where a new episode would come on each week at a specific time.

```json
"21": {"tags" : "xfiles", "sequence": "prime"},
```

### Can be tied to multiple slots across the same week
This would be the 'syndication' use case, where a show will air every weekday at a specific time.

```json
"17": {"tags" : "xfiles", "sequence": "daily"},
```

### Supports multiple sequences of same show
This is the use case where a show is in prime time with new episodes each week AND other episodes are being played in syndication on the same channel at one or more other times per week. For example, you might have `X-Files` running weekly on Friday in prime time, but also have syndication playing daily in the late afternoon. 

```json
"17": {"tags" : "xfiles", "sequence": "daily"},
```

then, on Friday's, we have this entry:

```json
"21": {"tags" : "xfiles", "sequence": "prime"},
```

In this case, the sequence named `daily` will increment by 1 each day. Because the sequences have different names, `xfiles-daily` will not impact the episode ordering in `xfiles-prime`, which will increment by 1 each week.

### Sequence start and end points
In this use case, you want to run multiple sequences of a show, but want them to be on different intervals and playing different parts of the series. Consider the case above, where you want new episodes to play in primetime while old episodes are playing on syndication.

If we want to restrict the daily to older episodes, use the `sequence_start` and `sequence_end` properties. 
```json
"17": {"tags" : "xfiles", "sequence": "daily", "sequence_start": 0.0, "sequence_end": 0.75},
```

then, on Friday's, we have this entry:

```json
"21": {"tags" : "xfiles", "sequence": "prime", "sequence_start": 0.75, "sequence_end": 1.0},
```

In this case, the `xfiles-daily` sequence will start on the first episode and play up-to 75% in the series. The 'xiles-prime` will start at the episode that is 75% of the way through the series and play to the end. 

Values are expressed as a percentage of the overall count of episodes in the series. Series sequences loop after they reach the `sequence_end` back to `sequence_start` and then play again to `sequence_end`.

### Shows from series can also be played randomly 
Handles being able to play the show randomly without effecting any other ongoing sequences. In the example below, a sequence is not specified, so it will not impact the episodes in any sequences.

```json
"21": {"tags" : "xfiles"},
```

### Persists across catalog rebuilds and new schedules
Catalog rebuilds should not impact sequences at all. When new time is added to the schedule, the sequence will pick up with the next episode.

When a schedule is deleted, the sequence will rewind itself to the time when the schedule was deleted so that when you create a new schedule, you can pick up right where you left off. It also provides command line arguments to support rebuilding sequences and scanning your configuration for new sequences.

### Multiple Tags in a Slot
FieldStation42 supports multiple tags per slot, and these can also be a part of a sequence:

```json
"18": {"tags" : ["friends", "seinfeld"], "sequence": "prime"},
```

In this case, we would have two sequence `friends-prime` and `seinfeld-prime` and they would each be played in their order.

### Caveats for Content Storage
- The series is stored under a single tag and there are no shows that are not part of the series included in that folder
- The series folder can be organized with sub-folders - like one season per sub-folder
