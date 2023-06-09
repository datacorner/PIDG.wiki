# Welcome to the pyBPPIBridge wiki

This project proposes a bridge between Blue Prism Process Intelligence (alias BPPI) and some external data sources (like files, databases, SAP and Blue Prism). Its purpose is to access these external data, collect them and automate their importation into a BPPI instance (cloud or on-prem). By executing a TO DO into the BPPI repository it's also possible to performs some transformations into BPPI and load the result dataset directly in one or several projects. 
![BPPI Bridge principle](img/schema.png)

This is the menu of this documentation/wiki:
* [Architecture, how it works](https://github.com/datacorner/pyBPPIBridge/wiki/Architecture)
* [Requirements](https://github.com/datacorner/pyBPPIBridge/wiki/Requirements)
* Managing External CSV file
* Managing External Excel Spreadsheet (xls, xlsx, xlsm, xlsb, odf, ods and odt)
* Managing External XES File
* Requesting data from ODBC Data Sources (checked with SQL Server) by using an configurable SQL query
* Gathering logs from the Blue Prism repository (Can gather all the session logs for a specified process)
* SAP Read Table via SAP RFC