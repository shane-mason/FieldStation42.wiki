Note: This feature is in development on the liquid-scheduler branch - it will be merged into the main branch once completed.

## Features:

### Flexible, Fluid Scheduling
Up to now, FS42 has supported a very naive notion of scheduling: that most shows are 30 minutes, 1 hour or 2 hours in duration. This works perfectly well for traditional broadcast networks, but does not expand to the concepts of cable television with a broader array of network types. 

Liquid Scheduler allows full controls over scheduler increments by introducing the configuration concept of `schedule_increment=N` where N is the number of minutes in duration. Meaning, schedules will be generated to always end on those increments. For example, traditional networks tend to use 30 minute blocks, meaning most shows are 30, 60, 90 or 120 minutes in length, but may occasionally go to longer, but always tend to end on an even increment of 30 minutes. A movie channel may only have 5 minute increments with a few short bumps in between. Other channels may have no buffering, breaks or station identifications at all.

* By default shows are set to end in 30 minute increments
* * A 22 minute show will be buffered to 30 minutes in length
* * A 47 minute show will be buffered to 60 minutes in length
* * A 78 minute show will be buffered to 90 minutes in length and so on
* Set `schedule_increment=N` and shows will be be buffered to end in N minute increments
* * If N=5 a 22 minute show will be 25 min and a 47 min show will be 50 
* * If N=0, the schedule will not be buffered with commercials or bumps
* Works with existing configurations - no updates required for default.

### Schedule Duration & Persistence
Currently, FS42 has a very rigid approach to generating schedules: it only generates for the current week and overwrites whatever was schedule before. Schedules are stored as JSON files, one file per hour for the duration of the schedule.

Liquid scheduler introduces the concept of incremental schedule generation. You can choose how long to add (a day, 7 days, a month and so on) and it will not overwrite the existing schedule but will add time to the end. You can still choose to start from scratch, but you don't have to. 
