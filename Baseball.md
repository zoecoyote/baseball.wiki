## Welcome to the baseball wiki!
Thank you for the kind welcome!

This repository will originally contain various scripts used to download and process json data from mlb.com and in the future possibly more.

Scripts are written in bash shell (.sh extension) and perl (.pl ). Bash scripts run under Linux/Unix and manage the sqlite databases and moving file around in the file ststem. They call perl scripts to do process files.

### get_gameids.sh
Every morning at 2am after the previous day of baseball has been completed the server wgets a json file from mlb.com containing a list of all new games for today in json format. The shell script then calls parse_day.pl to decode the json and create an mlbgames.csv file into a scratch data directory. This script will then import mlbgames.csv into the mlbgames table of the database containing all current year data, current.db.

The mlbgames table is described in sql with the mlbgames.sql file imported into this repository. This table drives all other scripts that get executed during the day.
### parse_day.pl

