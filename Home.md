# Armada Wiki

## Installation

To install and run Armada, you will need the armada.jar and agent.jar files, and a MySQL database. 

On the machine functioning as the server, you need:
* a copy of Armada.jar 
* set up a MySQL database with a schema called “armada”, that has the username “armada” and the password “armada”

On any machine running a container (which may or may not be the one running Armada), you need:
* a copy of Agent.jar

Once the initial setup is complete, Armada can be started with the following command:<br>
`$ java -jar armada.jar &`

Agents can be started with this command:<br>
`$ java -jar agent.jar http://armada:8083/ 
  http://cadvisor:8890/api/v1.2/docker & `

Once Armada is running and a container is deployed, all you have to do is start an Agent on the any machine where a Docker container is running and the Agent will automatically send data back to the dashboard.

## Using Armada

Once Armada is running, and agents have been deployed, you can monitor the containers through the Armada Dashboard. The Dashboard gives a simple overview of what is running, and if there are problems of which the user should be aware.

![image of the dashboard](https://github.com/DePaul2015SEStudioTeam1/armada/blob/gh-pages/images/dashboard.jpg)

The page consists of a graph showing the number of containers in different status over the past 24 hours, a pie chard with the current status of each container, and a graph showing the count of running containers over the past 24 hours. Below all of that is a table, which lists the containers individually. 

![detailed view of the settings menu](https://github.com/DePaul2015SEStudioTeam1/armada/blob/gh-pages/images/settings.jpg)

All of the components are color coded, red, yellow, and green. The color is determined by user defined settings in the upper right hand corner. Green is for containers running well below the thresholds, yellow for containers that are 75% of the way to any of their thresholds, and red if any thresholds have been breached.

### Container Status in Past 24h

![detailed view of container status in past 24 hours graph](https://github.com/DePaul2015SEStudioTeam1/armada/blob/gh-pages/images/containerStatusPast24h.jpg)

This graph’s vertical axis is the total number of containers running, and its horizontal axis is each of the last 24 hours. Therefore, each bar represents the number of containers that were running that hour. Each bar is some combination of green, yellow, and red, reflecting the number of containers in each status that hour.


### Current Container Status

![detailed view of status chart highlighting containers in status OK](https://github.com/DePaul2015SEStudioTeam1/armada/blob/gh-pages/images/currentContainerStatusOK.jpg)   ![detailed view of status chart highlighting containers in status warn](https://github.com/DePaul2015SEStudioTeam1/armada/blob/gh-pages/images/currentContainerStatusWarn.jpg)   ![detailed view of status chart highlighting containers in status error](https://github.com/DePaul2015SEStudioTeam1/armada/blob/gh-pages/images/currentContainerStatusError.jpg)

This pie chart is a quick reference to show how many containers are in each status as a fraction of the total number currently running.


### Container Count in Past 24h

![detailed view of the container count in past 24 hours graph](https://github.com/DePaul2015SEStudioTeam1/armada/blob/gh-pages/images/containerCountPast24h.jpg)

This graph shows how many containers (the vertical axis) were running each hour (the horizontal axis) for each of the past 24 hours.


### The Table

![detailed view of the table from the dashboard](https://github.com/DePaul2015SEStudioTeam1/armada/blob/gh-pages/images/table.jpg)

The table shows the name of each container that is running, as well as a variety of statistics about its resource usage. The user can select how many entries are shown, search by a container name, and sort them by any of the columns. A container running normally will be shown with a black background. Any container that has reached the warning satis will have a yellow background, and any that has breached a threshold will have a red background. 

![detailed view of the container details window](https://github.com/DePaul2015SEStudioTeam1/armada/blob/gh-pages/images/containerDetails.jpg)

A container can be clicked on to show its individual CPU use, memory use, and disk use, hour by hour, for the past 24 hours.