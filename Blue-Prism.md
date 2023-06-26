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
There are 3 differents ways to gather the Blue Prism logs data. You can choose the one which fits the most with your constraints and expectations:
* **[By Connecting directly to the Blue Prism Repository](Blue-Prism-Repository)** Using an ODBC Connection String (on the BP Repository SQL Server / Read only the log tables). Of course to make it works the Blue Prism DB Connection is needed and some rights (like read privileges are needed for some log table).
* **[By using the VBO to generate the logs when running the Process](Blue-Prism-vbo)** This usage needs to modify the Blue Prism Process design in adding some actions (VBO) to effectively makes the trace in a separated file. This approach enables any customization as the vbo can be adapted to any needs, and does not need any access to the Blue Prism Repository or the Blue Prism API.
* **[By using the Blue Prism API (REST)](Blue-Prism-api)** From the Blue Prism 7.x Blue Prism APIs (Restful) which enables to gather the logs after executing a Session. This integration is slower and cannot gather the same level of execution data as the Repository integration however it does not access to the Blue Prism Database (Repository).

## Pros and Cons of each approaches
| Characteristics  | BP Repository | VBO Uses | BP APIs |
| :---             |     :---:     |   :---:  | :---:   |
| DB Access rights | Yes (read on 3 tables)  | No | No |
| Logs data | All logs data (+ variables)  | Custom | Limited |
| BP API installed | No  | No | Yes |
| Delta/Full Load | Yes  | No | No |
| Customization | No  | Yes | No |
| BP Process Design update needed | No  | Yes | No |
| BP Process Log configuration (Enable/Disable) dependency | Yes  | No | Yes |
