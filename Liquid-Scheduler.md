Note: This feature is in development on the liquid-scheduler branch - it will be merged into the main branch once completed.

Features:
Allows full controls over scheduler increments
* By default shows are set to end in 30 minute increments
* * A 22 minute show will be buffered to 30 minutes in length
* * A 47 minute show will be buffered to 60 minutes in length
* * A 78 minute show will be buffered to 90 minutes in length and so on
* Set `schedule_increment=N` and shows will be be buffered to end in N minute increments
* * If N=5 a 22 minute show will be 25 min and a 47 min show will be 50 
* * If N=0, the schedule will not be buffered with commercials or bumps
* Works with existing configurations - no updates required.
