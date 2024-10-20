## Starting the player
To start the player, change to the top level of the report and activate the python virtual environment

`source env/bin/activate`

And then run the player with:

`python3 field_player.py`

It will automatically start playing the scheduled content for the first configured channel.

Note: This will fail if you have not already generated a weekly schedule using `station_42.py`

## Changing the station
The player listens to the file specified by `channel_socket` in `confs/fieldStation42_conf.py` for commands to change the channel. To change the channel, just open the file file in any text editor and save any text (it doesn't matter what). The field_player monitors this file and will change to the next station configured in `main_config` in `confs/fieldStation42_conf.py`- or you can use the following command to cause a channel change:

`echo anything > runtime/channel.socket`
