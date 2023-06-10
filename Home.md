# Welcome to the pyBPPIBridge wiki

This project proposes a bridge between Blue Prism Process Intelligence (alias BPPI) and some external data sources (like files, databases, SAP and Blue Prism). Its purpose is to access these external data, collect them and automate their importation into a BPPI instance (cloud or on-prem). By executing a TO DO into the BPPI repository it's also possible to performs some transformations into BPPI and load the result dataset directly in one or several projects. 
![BPPI Bridge principle](img/schema.png)

This is the menu of this documentation/wiki:
* [Architecture](https://github.com/datacorner/pyBPPIBridge/wiki/Architecture)
* [Requirements](https://github.com/datacorner/pyBPPIBridge/wiki/Requirements)
* [Global Configuration](Global-configuration)
* [Gathering logs from the Blue Prism](Blue-Prism) (Can gather all the session logs for a specified process)
* [Importing External CSV file](CSV-File.md)
* Importing External Excel Spreadsheet (xls, xlsx, xlsm, xlsb, odf, ods and odt)
* Importing External XES File
* Collecting data from ODBC Data Sources (checked with SQL Server) by using an configurable SQL query
* Gathering SAP Table data via SAP RFC