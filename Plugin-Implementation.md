# Plugin
The Prometheus Monitoring Plugin was implemented using the Open Baton Monitoring Plugin SDK. The SDK enabled this plugin to be easily integrated with Open Baton.

## Programming structure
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