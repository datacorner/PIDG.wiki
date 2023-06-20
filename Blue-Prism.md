# Blue Prism Process Performance Management

## The video (click on the image below) ...
[![All in 10 minutes](img/bpvideo.JPG)](https://www.youtube.com/watch?v=d1RzGNbzgTQ)

## Why ?
This Blue Prism to BPPI bridge leverages the BPPI API and the Blue Prism logs (from the session) to provides all the needed information for investigating and/or monitoring a Blue Prism Process behavior or just reporting some KPIs (technical and/or business). Using this bridge is pretty easy as you just have to launch a command line (CLI).
![BP Health Check](img/whybpHC.png)
But why using such bridge like this ?
* Because the RPA Processes SLAs are at risk ?
* Maybe because there any critical business or system exceptions we should focus on ?
* Which BP Digital Worker, BP Processes or VBO are slowing down … Why & where ?
* What are all the process variations or exceptions we should take care of ?
* Where do the exceptions slip in, fail, slowdown ?
* Do we have to alert the business ? But how ?
* For many other reasons ...

Most of the COE struggle in analysing how their Digital Workers are really performing ! For example, it's really hard and needs a lot of effort to:
* Detect all the bottlenecks, latencies, troubles in their BP automates (for example when an app takes too long to answer, etc.)
* Easily define and provide concrete KPI and dashboards for their management team 
* List all the deviations and business/technical exceptions that really happens in practice across their DWs
* Be proactive or just be alerted when for example a process takes too long, or any kind of out of SLA or other abhorrent behaviors
* Simulate and estimate the impact of a change when changing an automate, adding transformations, redesigns, and optimizations

![image](img/BPDwHc2.png)
**This solution brings a real answer to those points and takes somes minutes to be set up !**

## Gathering the Blue Prism execution logs
![image](img/bpDWPerf.png)
There are 2 ways to gather the Blue Prism logs data:
* **By Connecting directly to the Blue Prism Repository** using an ODBC Connection String (on the BP Repository SQL Server / Read only the log tables). Of course to make it works the Blue Prism DB Connection is needed and some rights (like read privileges are needed for some log table).
* **By using the VBO to generate the logs when running the Process**. However this usage needs to modify the Blue Prism Process designin adding some actions (VBO) to effectively makes the trace in a separated file.

## About the Direct connectivity to the Blue Prism Repository
### Characteristics
These are some characteristics of this bridge:
* Gather logs from a selected Blue Prism process (use the processname parameter)
* Can collect the Blue Prism variable values (only the desired ones)
* Include or not the Objects/VBO logs (use the includevbo option). By including the VBOs activities it's possible to have a full view of the Process Execution.
* Support BP Unicode or BP Non-Unicode Logs (use the unicode option)
* Can gather Blue Prism logs data between 2 dates (use the command line todate and/or fromdate). 
* Support Delta or Full load (use the delta option).
* Filter out/remove the selected stage types (For that, just use the stagetypefilters ini parameter an list all the stages types code not desired)
* Can exclude all the Start and End stages except the First & Last one in the BP parent process (the ones in the Main Page). By this way it removes Starts and Ends potential duplicates (which exists on each pages & VBOs)

### Execute (from Command line)
* **-sourcetype** (Mandatory) blueprism
* **-configfile** (Mandatory) Config file with all configuration details (INI format) / must follow the INI format rules. Example/Template -> See the [config.ini-template](https://github.com/datacorner/pyBPPIBridge/blob/main/config.ini-template) (rename it as an *.ini file)*
* **-fromdate** [Optional] From Date filtering (Delta load) (Format expected YYYY-MM-DD HH:MM:SS)
* **-todate** [Optional] To Date filtering (Delta load) (Format expected YYYY-MM-DD HH:MM:SS)
### Example
Launch the program in the shell (windows or linux) command line like this:
```
$ python3 bppibridge.py -sourcetype blueprism -configfile {config.ini} [-fromdate YYYY-MM-DD HH:MM:SS] [-todate YYYY-MM-DD HH:MM:SS]
```

### High level architecture
The solution can be installed anywhere and just need:
* To have access via ODBC to the Blue Prism Repository
* To have access to the BPPI server (via its own REST APIs)
* To have Python 3.10.* installed with the needed packages

![Architecture](img/bparchitecture.png)
### Configuration
The Bridge's configuration can be done in several steps.

#### Pre-Requisites
The Bridge must access to some Blue Prism Repository tables:
  * **BPASession**
  * **BPAResource** 
  * **BPASessionLog_NonUnicode** or **BPASessionLog_Unicode**
the SQL Server credentials are obviously mandatory, but it's also important to ensure to have the read access privilege to those tables.

*Note: In Blue Prism it's possible to deactivate the trace (log) for each stage (Enabled, Disabled or on Error only), to be able to gather those logs after executing a Blue Prism Process it's mandatory to enable the logs for the stages you want to import into BPPI (Disabling the logs prevents Blue Prism to make some entries in the Blue Prism Reposotory).*
#### BPPI
It's mandatory to create a Data Source in the BPPI Repository. At the end of this processus, BPPI provides a token needed for the configuration file.

See § [BPPI Configuration](BPPI Configuration.md)

#### The configuration file (ini)
Before using the bridge it's mandatory to create a configuration file. This configuration files is at the INI format (with sections and entries).
##### The Blue Prism Repository Access 
This access is done via a SQL Server ODBC Connection string.
Fill out the **[database]** section like this:
Only two entries are necessary:
* **connections** specifies the ODBC connection String. ODBC Connection String example: DRIVER={ODBC Driver 18 for SQL Server};SERVER=localhost\SQLEXPRESS;DATABASE=;UID=;PWD=***;ENCRYPT=No
* **query** specifies the query template to use to query the Blue Prism Repository. don't change it except if you're really sure of what you're doing (at your own risk).
```
[database]
connectionstring=DRIVER={ODBC Driver 18 for SQL Server};SERVER={server Name}\{DB Instance};DATABASE={DB Name};UID={Username};PWD={Password};ENCRYPT=No
# filename which contains the SQL query 
query=bplogs.sql
```
##### Blue Prism
it's possible to configure the way the bridge will gather and manage the Blue Prism logs just by managing theses entries into the **[blueprism]** section:
* **processname** Specifies the Process Name (only one Process can be investigated currently)
* **parameters** Here you can put the name of the parameters to gather from the BP log files (into the xmlattributes field). These parameters are in fact the variables which are managed by Blue Prism while executing the Blue Prism Process. Just put a list of those variables separated by a comma.
* **stagetypefilters** Your can list here (separated by a comma) all the stages types (by using their code) you want to filter out. Some example here :
    * 1 (always remove this one)
    * 2 -> Action
    * 4, 65536 -> Decision
    * 8 -> Calculation
    * 536870912 -> Multi Calculation
    * 128 -> Call page
    * 1024, 262144 -> Start
    * 2048 -> End
    * 131072 -> Writer
    * 262144 -> Navigate
    * 4194304 -> Wait
    * 16777216 -> Alert
    * 33554432 -> Exception
* **includevbo** (yes/no) Include or not (yes/no) the VBO logs. If no only the Blue Process logs are collected.
* **unicode** Indicates if we query the Unicode log table or not.
* **startendfilter** (yes/no) Only keep the Start and End stages in the main Process page (remove all the other Start & End stages in the VBOs and other pages)
* **mainprocesspage** if startendfilter=yes, this contains the name of the main Process page (by default Main Page)
* **delta** (yes/no) delta load activated, if no -> full load
* **deltafile** file where the latest timestamp load is saved (for the delta load only)

*Configuration example:*
```
[blueprism]
processname=IFA Application Process
parameters=Customer Number,Product,Investment,Deposit,Reason Text
stagetypefilters=1,4,65536,8,536870912
includevbo=yes
unicode=no
startendfilter=yes
mainprocesspage=Main Page
delta=yes
deltafile=delta.tag
```

##### BPPI Access
See the [BPPI Configuration chapter](Global-configuration.md)

##### Log configuration
See the [BPPI Configuration chapter](Global-configuration.md)

##### Event management (filtering or renaming)
See the [BPPI Configuration chapter](Global-configuration.md)

The solutions also enables to make some changes in the stages names and also filter out some of them by using their name. To make that possible it's possible to provide a table (in a csv file) with only two columns. When using Blue Prism as a source by default the first column is a combination of several fields which provides the unique identifier of a stage name (see below). This identifier is used to match with the first column.

* First columns contains the name of the real stage name. The format must respect this norm : *{VBO|PROC}/{Process or Object Name}/{Process Page or VBO Action}/{Stage name}*
    * **{VBO|PROC}** means the stage comes from a VBO or a Blue Prism Process
    * **{Process or Object Name}** Process or Object name
    * **{Process Page or VBO Action}**: Process Page (tab) or Object/VBO Action
    * **{Stage name}** Stage Name
* Second columns contains:
    * The new name (that will appear in BPPI) if there's something filled out
    * if nothing, this stage name is simply removed

in the **[events]** section, you must specify then:
* **map** (yes|no) if you want this mapping/filtering to happen or not
* **maptable** filename with the above table

```
[events]
# Map the event names in the source dataset with a event map file (CSV file with two columns)
map=no
maptable=./test/evtmap.csv
```

## Using the VBO to generate the logs when running the BP Process
### Characteristics
If it's not possible to get the DB Access to the Blue Prism Repository, you can also use the vbo (in the vbo folder) to create the needed logs. However this usage needs you modify the Blue Prism Process to add a new Blue Prism Action each time you want to add a new step trace in the process executed.

### VBO description
The vbo provided (pyBPPIBridgeLog) is really simple and can also be modified according to you needs. For example you can decide to add other attributes like the Machine Name, the user, etc. You can also modify its interface to add other new attributes.
By default the pyBPPIBridgeLog VBO has 2 actions:
1) **[Init]** it's necessary to call this method at the Process start. It initialize the file where the logs will be created and also build internally the Timeline ID.
2) **[Trace]** Call this action everytime you need to add a new entry in the log file. The only mandatory parameter is the Event ID, put here the name of the current business step you need to log.

![BP design](img/bp_design.png)

### Log file generated
The log file generated is a CSV file with the "|" separator basically proposes the 3 BPPI mandatory fields in this order:
1) Timestamp
2) Timeline ID
3) Event ID

*Example:*
```
20/06/2023 07:08:32|BenoitCayla-MYSERVER012-14076-2006202307083108|Start Process
20/06/2023 07:08:34|BenoitCayla-MYSERVER012-14076-2006202307083108|Open Apps
20/06/2023 07:09:05|BenoitCayla-MYSERVER012-14076-2006202307083108|Get Customer informations
20/06/2023 07:09:24|BenoitCayla-MYSERVER012-14076-2006202307083108|Check Eligibility
20/06/2023 07:09:33|BenoitCayla-MYSERVER012-14076-2006202307083108|Rejected
20/06/2023 07:09:37|BenoitCayla-MYSERVER012-14076-2006202307083108|Finalize
20/06/2023 07:09:47|BenoitCayla-MYSERVER012-14076-2006202307083108|End Process
20/06/2023 07:12:21|BenoitCayla-MYSERVER012-14076-2006202307122112|Start Process
20/06/2023 07:12:23|BenoitCayla-MYSERVER012-14076-2006202307122112|Open Apps
20/06/2023 07:12:49|BenoitCayla-MYSERVER012-14076-2006202307122112|Get Customer informations
20/06/2023 07:13:08|BenoitCayla-MYSERVER012-14076-2006202307122112|Check Eligibility
20/06/2023 07:13:17|BenoitCayla-MYSERVER012-14076-2006202307122112|Rejected
20/06/2023 07:13:22|BenoitCayla-MYSERVER012-14076-2006202307122112|Finalize
20/06/2023 07:13:31|BenoitCayla-MYSERVER012-14076-2006202307122112|End Process
```

The **Timeline ID** created by the VBO is built by concatenating :
* The User Name
* The Machine Name
* The PID
* The Date and Time when the componet has been initialized (when calling the action Init)

### Loading the BP logs generated into BPPI
[Loading the generated logs is really simple by using the csv Bridge](CSV-File)

*Note: Don't forget to use the separator option when running the command line.*