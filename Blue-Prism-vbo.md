The aim of this page is to describe how to Gather the Blue Prism logs by using a VBO (to generate the logs). Before all, you can download the vbo in the /vbo folder and modify it if needed.
# Characteristics
If it's not possible to get the DB Access to the Blue Prism Repository, you can also use the vbo (in the vbo folder) to create the needed logs. However this usage needs you modify the Blue Prism Process to add a new Blue Prism Action each time you want to add a new step trace in the process executed.

# VBO description
The vbo provided (pyBPPIBridgeLog) is really simple and can also be modified according to you needs. For example you can decide to add other attributes like the Machine Name, the user, etc. You can also modify its interface to add other new attributes.
By default the pyBPPIBridgeLog VBO has 2 actions:
1) **[Init]** it's necessary to call this method at the Process start. It initialize the file where the logs will be created and also build internally the Timeline ID.
2) **[Trace]** Call this action everytime you need to add a new entry in the log file. The only mandatory parameter is the Event ID, put here the name of the current business step you need to log.

![BP design](img/bp_design.png)

# Log file generated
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

# Loading the BP logs generated into BPPI
[Loading the generated logs is really simple by using the csv Bridge](CSV-File)

*Note: Don't forget to use the separator option when running the command line.*