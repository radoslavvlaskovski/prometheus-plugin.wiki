In this section again it makes sense to divide the possible future work in two subsections : Auto Scaling Engine and Fault Management System. 

### Auto Scaling Engine

The integration with the Auto Scaling Engine was not completely implemented. It was shown in the Implementation, that an approach for registering VNFCs launched in Virtual Machines was implemented, but this requires changes in the Open Baton Framework. One possible way to approach this is once a VNFC has started - the Generic VNFM manager to send a request for Job Registration to the Prometheus Plugin and thereby making the VNFC ready for monitoring. 

### Fault Management System

Although some work was done towards the integration of the Prometheus Plugin with the Fault Management System, it was not concluded. There already exists an approach for creating new Alarms in the Prometheus Server, but this was not fully implemented as part of the Plugin. This can be done similar to the Zabbix Plugin, which is part of the Open Baton Framework, but taking in consideration the differences between the two platforms (Zabbix and Prometheus).