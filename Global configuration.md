# Global Configuration
The BPPI Data Brdige needs some mandatory and basics configuration to be functional. 
* Some entries must be filled out in the configuration file
    * The BPPI Connectivity for the APIs is mandatory

## BPPI
It's mandatory to create a Data Source in the BPPI Repository. At the end of this processus, BPPI provides a token needed for the configuration file.

See § [BPPI Configuration](BPPI-Configuration.md)

## The configuration file
Before using the bridge it's mandatory to create a configuration file. This configuration files is at the INI format (with sections and entries). this configuration is file is used in the command line when launching the script (here we use config.ini as configuration file):
```
$ python3 bppibridge.py -sourcetype blueprism -configfile {config.ini}
```
### BPPI Access
Those entries must be specified in the **[bppi]** section:
* **url** Specifies the BPPI URL (Note, please don't put the last slash at the end of the url)
* **token** this token is delivered after configuring the BPPI Datasource (Cf. [BPPI Configuration](BPPI-Configuration.md))
* **table** This contains the name of the Repository Table that is already created in the BPPI Repository (if it does exists yet, this table will be created at the first load).
* **todos** (yes/no) Launch the TO DO in BPPI
* **todolist** Contains a list of BPPI To do to execute after loading the data (the to do needs to be separated by a comma)
```
[bppi]
url=https://mybbpiserver.com
token=******
table=IFA_BP_Logs
todos=yes
todolist=TODO_IFA_BP_Logs
```

### Log configuration
It's also possible to configure the way the application logs/trace is managed.
* **logfolder** Specifies the Log file location (with a slash at the end)
* **logfilename** Specifies the Log file name
* **loglevel** (DEBUG|INFO|WARNING|ERROR) Log trace level 
* **logformat** Log Format (Python format), use a %% to escape the % sign (% is the only character that needs to be escaped) ([see the Python reference](https://docs.python.org/3/library/logging.html))
```
[other]
logfolder=C:\...\Demo\BP Logs\IFA (No Bulk)\
logfilename=bppi-bridge.log
loglevel=DEBUG
logformat=%%(asctime)s|%%(name)s|%%(levelname)s|%%(message)s
```

### Event management (filtering or renaming)
The solutions also enables to make some changes in the stages names and also filter out some of them by using their name. To make that possible it's possible to provide a table (in a csv file) with only two columns.

* First columns contains the name of event ID (in the source data)
* Second columns contains:
    * The new name (that will appear in BPPI) if there's something filled out. In this case the old (source) evend id is just replaced by this one.
    * if nothing, this event log (the entire row) is simply removed

in the **[events]** section, you must specify then:
* **map** (yes|no) if you want this mapping/filtering to happen or not
* **maptable** filename with the above table
* **eventcolumn** column name to map from the data source

```
[events]
# Map the event names in the source dataset with a event map file (CSV file with two columns)
map=no
maptable=./test/evtmap.csv
eventcolumn={column to map in the data source}
```