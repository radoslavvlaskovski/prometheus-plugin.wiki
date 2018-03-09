# Project structure
The following figure depicts the structure of the project.
[[images/project_structure.jpeg]]

## Network Function Virtualization Orchestrator (NFVO)
The NFVO is the main decision point in an NFV architecture. It has a complete overview over the available resources in the system. Through its reference point with the Virtualized Network Functions Manager (VNFM) it commands the allocation of the resources for the deployed Virtualized Network Functions (VNFs). For more information about Open Baton NFVO check this [Github repository](https://github.com/openbaton/NFVO).

## Generic VNFM
The Generic VNFM is an implementation of a VNFM following the ETSI MANO specifications. It is responsible for the allocation of resources to the VNFs, following the instructions from the NFVO. [Here](https://github.com/openbaton/generic-vnfm) you can find a complete information about this component of the NFV infrastructure.

## Docker VNFM
The Docker VNFM and the Docker VIM Driver are needed for deploying Docker containers. These containers are then monitored by the developed Prometheus plugin. For a detailed information about the Docker VNFM, see [this repository](https://github.com/openbaton/go-docker-vnfm).

## Docker VIM Driver
The Virtualized Infrastructure Manager (VIM) manages the allocation of hardware resources (computing, storage, network) for the virtualized infrastructure. The Docker VIM Driver implements this functionality, but is only limited to Docker environment. For a detailed information about the Docker VNFM, see [this repository](https://github.com/openbaton/go-docker-driver).

## OpenStack VIM Driver
OpenStack is a set of software tools for building and managing cloud computing platforms for public and private clouds. It is used as VIM in the NFV infrastructure. The OpenStack VIM driver allows the NFVO and the VNFM to interact with the virtualized infrastructure (also called Point of Presence (PoP)) managed by OpenStack. For more information about the OpenStack driver visit [this repository](https://github.com/openbaton/openstack4j-plugin).

## Container Advisor (cAdvisor)
cAdvisor is used for monitoring of resources and performance characteristics of running Docker containers.

## Node Exporter
Node exporter is used by Prometheus as an exporter for hardware and OS metrics. It allows Prometheus to monitor these metrics. 

## Open Baton Auto Scaling Engine (ASE)
The ASE is an external functional element to the ETSI NFV architecture. It is capable of dynamically adapting a network service based on policies provided by the mobile operator. The ASE implementation of the Open Baton NFV framework is the Open Baton ASE, which is used for this project. For more information about Open Baton ASE check this [page](http://openbaton.github.io/documentation/autoscaling/).

## Open Baton Fault Management System (FMS)
The Open Baton FMS is an additional component of the framework, providing switch-to-standby and heal functionalities based on alarms received from the VIM. For more information about Open Baton FMS check this [page](http://openbaton.github.io/documentation/fault-management/).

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

## Configuration files

### prometheus.yml and alert.rules
The most important configuration file is the ```prometheus.yml``` file. For this project it looks like this:

[[images/prometheus-yml.png]]

In this case Prometheus monitors the metrics of two jobs - itself and ```cadvisor```. The ```alert.rules``` allow the definition of alert conditions based on the Prometheus expression language. The ```alert.rules``` for this project are the following:

[[images/alert-rules-2.png]]

### config.yml
Prometheus sends the alert notifications to the Alertmanager. The Alertmanager then sends them to an external service based on its ```config.yml```. In this case the external service is the developed Plugin. The configuration file of the Alertmanager is:

[[images/alertmanager-config.png]]

## Docker compose files
Docker compose is used to start the Open Baton framework and the Prometheus Monitoring System (using Docker images). The files needed to start the services are located in this [folder](https://github.com/radoslavvlaskovski/prometheus-plugin/tree/master/openbaton-compose).

# Example
The following figure shows an alerting response to the plugin from the Alertmanager. In this case the ```cadvisor``` container has been stopped and the ```service_down``` alarm has been activated. The status of the alert has been changed to ```firing```.

[[images/json-prometheus.png]]

The Prometheus dashboard shows the alert notification as well.

[[images/alerts_1-active.png]]

After the restart of ```cadvisor``` the status of the alert changes to ```resolved```. The following figure depicts the response of the Alertmanager to the plugin.

[[images/json-prometheus-resolved.png]]

And the updated Prometheus dashboard:

[[images/alerts_2_0-active.png]]