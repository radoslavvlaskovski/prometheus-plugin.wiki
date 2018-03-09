# Plugin
The Prometheus Monitoring Plugin was implemented using the Open Baton Monitoring Plugin SDK. The SDK enabled this plugin to be easily integrated with Open Baton.

## Programming structure
The Prometheus Monitoring Plugin has three main classes: 
* [The Prometheus Sender](https://github.com/radoslavvlaskovski/prometheus-plugin/blob/master/src/main/java/PrometheusSender.java)
* [The Monitoring Agent](https://github.com/radoslavvlaskovski/prometheus-plugin/blob/master/src/main/java/PrometheusMonitoringAgent.java)
* [The Job Registration Handler](https://github.com/radoslavvlaskovski/prometheus-plugin/blob/master/src/main/java/Handler.java)

### The Prometheus Sender

The Prometheus Sender class is the class, which connects the plugin to the Prometheus Server. It has the following structure:

* **Constructor** - The Constructor of this creates an instance by specifying the IP and port of the Prometheus server. 
* **Instant Query** - The Instant query function queries data from the Prometheus Server. It is not used in the Plugin Agent, but is implemented because in the future it might be useful. 
* **Range Query** - The Range query function queries data for a specific period and step. The period is where the time slot starts and the end of the time slot is the current time. The step is specified in seconds and represents in what steps does the data have to be represented. 

### The Job Registration Handler

### The Monitoring Agent

This class is implemented using the Open Baton [Monitoring Plugin SDK](https://github.com/openbaton/NFVO/blob/master/monitoring/src/main/java/org/openbaton/monitoring/interfaces/MonitoringPlugin.java). 

Below are discussed the functions that were implemented and how they connect to the Prometheus Sender.