# Blue Prism Process Intelligence (BPPI) Configuration 

Before using this bridge it's mandatory to configure BPPI to enable such importation like this. To do that you must have enough rights to create a DATA SOURCE into the BPPI Repository. This configurations provides a token that will be necessary to use the BPPI API and then get access to the BPPI Repository.

These are the steps to follow in this order:
1) After logging to BPPI, click on the Repository button (on the left pane):

![Repository button](img/repobutton.png)

2) Into the BPPI reposotory navigate and select the DATA SOURCES (menu on the top):

![Repository button](img/datasources.png)

3) Then create a ne Data Source by clicking on the [Add database configuration]. This button is at the bottom, below all the datasources already created:

![Repository button](img/adddb.png)

4) A new form is displayed :

![Repository button](img/dsform.png)

* Give a unique name (internal) of this Data Source connection
* All the informations are not used. Some of them are mandatory fields (like username, password, etc.) but not used, so just put something in those fields like Dummy string. Don't worry about these configuration they will be filled out later (in the configuration file)
* Click on save

5) A token must have been created, you can copy it for the bridge configuration:

![Repository button](img/token.png)