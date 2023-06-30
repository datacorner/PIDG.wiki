This project proposes a bridge between Blue Prism Process Intelligence (alias BPPI) and some external data sources (like files, databases, SAP and Blue Prism). Its purpose is to access these external data, collect them and automate their importation into a BPPI instance (cloud or on-prem). By executing a TO DO into the BPPI repository it's also possible to performs some transformations into BPPI and load the result dataset directly in one or several projects. 
![BPPI Bridge principle](img/schema.png)

This is the menu of this documentation/wiki:
* [How the Bridge works ?](how-it-works)
* [Architecture](https://github.com/datacorner/pyBPPIBridge/wiki/Architecture)
* [Requirements & Installation](https://github.com/datacorner/pyBPPIBridge/wiki/Requirements)
* [Global Configuration](Global-configuration)
* [Gathering logs from the Blue Prism](Blue-Prism)
* [Importing External CSV file](CSV-File)
* [Importing External Excel Spreadsheet](Excel-File)
* [Importing External XES File](XES-File)
* [Collecting data from ODBC Data Sources](ODBC)
* [Gathering SAP Table data via SAP RFC](SAP-RFC-Table)