The goal of creating this Monitoring Plugin is to integrate it with the Open Baton Framework in such a way, that it can be used together with the Open Baton Auto Scaling Engine and Fault Management System. Therefore it makes sense to divide the Evaluation in two parts - one for each component mentioned above. Before that the setup will be introduced.

## Prometheus setup

### Configuration files
The most important configuration file is the ```prometheus.yml``` file. For this project it looks like this:

[[images/prometheus-yml.png]]

In this case Prometheus monitors the metrics of two jobs - itself and ```cadvisor```. The ```alert.rules``` allow the definition of alert conditions based on the Prometheus expression language. The ```alert.rules``` for this project are the following:

[[images/alert-rules-2.png]]

### config.yml
Prometheus sends the alert notifications to the Alertmanager. The Alertmanager then sends them to an external service based on its ```config.yml```. In this case the external service is the developed Plugin. The configuration file of the Alertmanager is:

[[images/alertmanager-config.png]]

### Docker-Compose setup
Docker compose is used to start the Open Baton framework and the Prometheus Monitoring System (using Docker images). The files needed to start the services are located in this [folder](https://github.com/radoslavvlaskovski/prometheus-plugin/tree/master/openbaton-compose).

### Auto Scaling Engine Integration

### Fault Management System Integration

Since the integration with The Fault Management System was not implemented, here only the integration with the Prometheus Alarm manager will be discussed. The following figure shows an alerting response to the plugin from the Alertmanager. In this case the ```cadvisor``` container has been stopped and the ```service_down``` alarm has been activated. The status of the alert has been changed to ```firing```.

[[images/json-prometheus.png]]

The Prometheus dashboard shows the alert notification as well.

[[images/alerts_1-active.png]]

After the restart of ```cadvisor``` the status of the alert changes to ```resolved```. The following figure depicts the response of the Alertmanager to the plugin.

[[images/json-prometheus-resolved.png]]

And the updated Prometheus dashboard:

[[images/alerts_2_0-active.png]]
