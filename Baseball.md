## Welcome to the baseball wiki!
Thank you for the kind welcome!

This repository will originally contain various scripts used to download and process json data from mlb.com and in the future possibly more.

Scripts are written in bash shell (.sh extension) and perl (.pl ). Bash scripts run under Linux/Unix and manage the sqlite databases and moving files around in the file system. Bash scripts call perl scripts to process files. 

In order to avoid some perl bug from contaminating databases; perl scripts can only read, never write directly into a database. If a perl script needs to change some database records it will write out an sql file (.sql) to be processed by the bash calling script.


### get_gameids.sh
Every morning at 2am after the previous day of baseball has been completed the server wgets a json file from mlb.com containing a list of all new games for today in json format. The shell script then calls parse_day.pl to decode the json and create an mlbgames.csv file into a scratch data directory then import mlbgames.csv into the mlbgames table of the current year database, current.db.

The mlbgames table is described in sql with the mlbgames.sql file imported into this repository. This table drives all other scripts that get executed during the day.
### parse_day.pl filename
This perl script is called by get_gameids.sh to generate mlbgames.csv representing new data for the mlbgames table in the sqlite current year database, current.db.

### datemap table
The datemap table is described by the uploaded datemap.sql file. It maps a date identifier to an index used by other scripts. The gameids.sh script updates the datemap table with current day.
### mlbgames table
This table contains a complete list of every game each day with a unique mlb.com identifier and other info. All scripts depend on mlbgames being complete so they know when other sources are missing data. It is described by the uploaded mlbgames.sql file.

