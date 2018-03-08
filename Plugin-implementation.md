# Project structure
![This figure](https://drive.google.com/open?id=1NckeOX7R1EYysSJrDqu77J7cxbudl5dt) depicts the structure of the project.

## Network Function Virtualization Orchestrator (NFVO)
The NFVO is the main decision point in an NFV architecture. It has a complete overview over the available resources in the system. Through its reference point with the Virtualized Network Function Manager (VNFM) it commands the allocation of the resources for the deployed Virtualized Network Functions (VNFs). For more information about Open Baton NFVO check this [Github repository](https://github.com/openbaton/NFVO).

# Plugin
The Prometheus Monitoring Plugin was implemented using the Open Baton Monitoring Plugin SDK. The SDK enabled this plugin to be easily integrated with Open Baton.

The Prometheus Monitoring Plugin has three main classes: 
* [The Prometheus Sender](https://github.com/radoslavvlaskovski/prometheus-plugin/blob/master/src/main/java/PrometheusSender.java)
* [The Monitoring Agent](https://github.com/radoslavvlaskovski/prometheus-plugin/blob/master/src/main/java/PrometheusMonitoringAgent.java)
* [The Job Registration Handler](https://github.com/radoslavvlaskovski/prometheus-plugin/blob/master/src/main/java/Handler.java)

### The Prometheus Sender

The Prometheus Sender class is the class, which connects the plugin to the Prometheus Server. It has the following structure:

* Constructor
* InstantQuery
* RangeQuery

### The Job Registration Handler

### The Monitoring Agent

This class is implemented using the Open Baton [Monitoring Plugin SDK](https://github.com/openbaton/NFVO/blob/master/monitoring/src/main/java/org/openbaton/monitoring/interfaces/MonitoringPlugin.java). 

Below are discussed the functions that were implemented and how they connect to the Prometheus Sender. 