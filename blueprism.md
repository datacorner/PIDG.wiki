# Usage 
This Data bridge leverages the BPPI API and loads the Blue Prism logs (session) directly into the BPPI Repository. Using this bridge is pretty easy as you just have to launch a command line (CLI).

# Capabilities
* Can connect directly to the Blue Prism Repository by using an ODBC Connection String (on the BP Repository SQL Server / Read only the log tables)
* Gather logs from a selected Blue Prism process (use the processname parameter)
* Collect only the Blue Prism variable from the list (parameters parameter in the ini file)
* Include or not the VBO logs (use the includevbo option). By including the VBOs activities it's possible to have a full view of the Process Execution.
* Support BP Unicode or BP Non-Unicode Logs (use the unicode option)
* Can gather Blue Prism logs data between 2 dates (use the command line todate and/or fromdate). 
* Support Delta or Full load (use the delta option).
* Filter out/remove the selected stage types (For that, just use the stagetypefilters ini parameter an list all the stages types code not desired)
* Can exclude all the Start and End stages except the First & Last one in the BP parent process (the ones in the Main Page). By this way it removes Starts and Ends potential duplicates (which exists on each pages & VBOs)

## Execute from Command line
* **-sourcetype** (Mandatory) blueprism
* **-configfile** (Mandatory) Config file with all configuration details (INI format) / must follow the INI format rules. Example/Template -> See the [config.ini-template](https://github.com/datacorner/pyBPPIBridge/blob/main/config.ini-template) (rename it as an *.ini file)*
* **-fromdate** [Optional] From Date filtering (Delta load) (Format expected YYYY-MM-DD HH:MM:SS)
* **-todate** [Optional] To Date filtering (Delta load) (Format expected YYYY-MM-DD HH:MM:SS)
## Example
Launch the program in the shell (windows or linux) command line like this:
```
$ python3 bppibridge.py -sourcetype blueprism -configfile {config.ini} [-fromdate YYYY-MM-DD HH:MM:SS] [-todate YYYY-MM-DD HH:MM:SS]
```

# Configuration
## Configuring BPPI
See § [BPPI Configuration](bppiconfig.md)
## Configure the Blue Prism Repository access
## Delta vs Full load
## Selecting the stages to import

