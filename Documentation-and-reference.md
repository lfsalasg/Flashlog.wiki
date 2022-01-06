# Flashlog properties and methods
## Setup or __construct() method
All of the following variables can be changed on runtime but it is recommended to set them before.
### savePath
Filepath for the log.
### overwrite
Indicates if the logfile should be overwritten everytime the scripts run the saveInFile() method. It is **False** by default
### max-size
The maximum allowable size (in bytes). By default Flashlog limits the size to 100Mb. Notice however that it will check the filesize _before_ writting the current log.
### backup 
If backup is set to **true** the Instance will try to create a second log file if one of the following conditions are fulfilled:
- The filesize is larger than the maximum allowable size.
- The file cannot be oppened or written.
### Maximum number of warnings
When parsing or sending information via streamer, the flashlog can generate warnings. It will however generate a fatal error if the number of warnings reach the maximunm number of warnings. By default is 0.
### String separator
When parsing the context for a certain record, Flashlog parses arrays as strings separated by a set of characters. By default is ','.

## Adding handlers
Use the `Flashlog::pushHandler($levels,$handler,$flow)` method to add handlers to the current instance. Th _$levels_ argument specifies to which levels this handler applies. Th _$handler_ is a callable function which must have only one argument i.e. the record itself. $flow is a boolean argument. If set to true, it will execute the next possible handler for the record. 

# Flashlog streamers
