# Load from an SAP Table via RFC
This Data bridge leverages the BPPI API by querying (via SAP RFC) a SAP Table and pushing those query results into a BPPI Repository Table (it's also possible to execute some To Do lists afterwards). Using this bridge is pretty easy as you just have to launch a command line (CLI).
## Pre-requisites
The RFC SDK (NWRFCSDK) must be installed as well as the [pyrfc package](https://sap.github.io/PyRFC) must be deployed. The needed libraries can be downloaded on the SAP web site or [here](https://github.com/mramachandrappa/sapnwrfcsdk)
## Capabilities
Get Data from a SAP Table (leverage the RFC_READ_TABLE BAPI) by using the SAP RFC protocol.
## Command line
* **-sourcetype** (Mandatory) saptable
* **-configfile** (Mandatory) Config file with all configuration details (INI format, see the template below) if a file is specified for the -configfile parameter the parameter file must follow the INI format rules. Example/Template -> see the [config.ini-template](https://github.com/datacorner/pyBPPIBridge/blob/main/config.ini-template)  (rename it as an *.ini file)
## Example
Launch the program in the shell (windows or linux) command line like this:
```
$ python3 bppibridge.py -sourcetype saptable -configfile {config.ini}
```
## Mandatory parameters in the Configuration file
Two parameters (in the sap section) are mandatory for that specific connection:
* **ashost** Host
* **client** SAP Cllient
* **sysnr** System Number
* **user** User
* **passwd** Password
* **saprouter** SAP Router (optional)
* **rfctable** RFC Table Name
* **rfcfields** List of fields to gather (separated by a comma
* **rowlimit** Row Count limit (Nb Max of rows retreived from SAP)

Example:

```
[sap]
# SAP Host name or IP
ashost=<SAP Server>
# SAP Client
client=000
# SAP System Number
sysnr=00
# SAP User
user=***
# SAP Password
passwd=***
# SAP Router (if any)
saprouter=...
# RFC Table to request
rfctable=<RFC Table Name>
# List of fields to gather (separated by a comma)
rfcfields=MANDT,AUFNR,AUART,REFNR,ERNAM,AENAM,KTEXT,BUKRS,LTEXT,ASTNR
# Row Count limit (Nb Max of rows retreived from SAP)
rowlimit=
```
