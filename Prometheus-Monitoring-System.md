# Prometheus Overview
Prometheus is an open-source systems monitoring and alerting toolkit originally built at SoundCloud. It is a monitoring platform that collects metrics from monitored targets by scraping metrics HTTP endpoints on these targets. Prometheus scrapes metrics from instrumented jobs, either directly or via an intermediary push gateway for short-lived jobs. It stores all scraped samples locally and runs rules over this data to either aggregate and record new time series from existing data or generate alerts. The main Prometheus server runs standalone and has no external dependencies. Most Prometheus components are written in Go, making them easy to build and deploy as static binaries. Prometheus works well for recording any purely numeric time series. It fits both machine-centric monitoring as well as monitoring of highly dynamic service-oriented architectures. In a world of microservices, its support for multi-dimensional data collection and querying is a particular strength.

# Getting started
This guide shows you how to install, configure and run the Prometheus monitoring system.

## Installation
[Download the latest release](https://prometheus.io/download/) of Prometheus for your operating system and CPU architecture. Extract it and go into the directory using the following command:
```
tar xvfz prometheus-*.tar.gz
cd prometheus-*
```
## Configuring Prometheus to monitor itself
Prometheus collects metrics from monitored targets by scraping metrics HTTP endpoints on these targets. Since Prometheus also exposes data in the same manner about itself, it can also scrape and monitor its own health. Although a Prometheus server that only monitors itself is not very useful, it is a good starting example. Save the following configuration into a file named ```prometheus.yml``` in the directory, where you extracted your Prometheus version.
```
global:
  scrape_interval:     15s # By default, scrape targets every 15 seconds.

  # Attach these labels to any time series or alerts when communicating with
  # external systems (federation, remote storage, Alertmanager).
  external_labels:
    monitor: 'codelab-monitor'

# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: 'prometheus'

    # Override the global default and scrape targets from this job every 5 seconds.
    scrape_interval: 5s

    static_configs:
      - targets: ['localhost:9090']
```
Check the [Prometheus configuration documentation](https://prometheus.io/docs/prometheus/latest/configuration/configuration/) for a complete information about the configuration options

## Starting Prometheus
To start Prometheus with your configuration file, change to the directory containing the Prometheus binary and run:
```
# Start Prometheus.
# By default, Prometheus stores its database in ./data (flag --storage.tsdb.path).
./prometheus --config.file=prometheus.yml
```
You should be able to access the Prometheus server at [localhost:9090](http://localhost:9090). You can verify that Prometheus is collecting metrics about itself by navigating to its metrics endpoint: [localhost:9090/metrics](http://localhost:9090/metrics).

# Alerting
Alerting with Prometheus is separated into two parts. Alerting rules in Prometheus servers send alerts to an Alertmanager. The Alertmanager then manages those alerts and sends the notifications to an external service.

## Alerting rules
Alerting rules allow you to define alert conditions based on Prometheus expression language expressions and to send notifications about firing alerts to an external service. The alerting rules are defined in ```<prometheus directory>/alert.rules``` file. An example of such file with one alert would be:
```
groups:
- name: example
  rules:
  - alert: HighErrorRate
    expr: job:request_latency_seconds:mean5m{job="myjob"} > 0.5
    for: 10m
    labels:
      severity: page
    annotations:
      summary: High request latency
```
The optional ```for``` clause causes Prometheus to wait for a certain duration between first encountering a new expression output vector element and counting an alert as firing for this element. In this case, Prometheus will check that the alert continues to be active during each evaluation for 10 minutes before firing the alert. Elements that are active, but not firing yet, are in the pending state. The ```labels``` clause allows specifying a set of additional labels to be attached to the alert. Any existing conflicting labels will be overwritten. The label values can be templated. The ```annotations``` clause specifies a set of informational labels that can be used to store longer additional information such as alert descriptions. The annotation values can be templated.

The ```$labels``` variable holds the label key/value pairs of an alert instance and ```$value``` holds the evaluated value of an alert instance.
```
# To insert a firing element's label values:
{{ $labels.<labelname> }}
# To insert the numeric expression value of the firing element:
{{ $value }}
```
Examples:
```
groups:
- name: example
  rules:

  # Alert for any instance that is unreachable for >5 minutes.
  - alert: InstanceDown
    expr: up == 0
    for: 5m
    labels:
      severity: page
    annotations:
      summary: "Instance {{ $labels.instance }} down"
      description: "{{ $labels.instance }} of job {{ $labels.job }} has been down for more than 5 minutes."

  # Alert for any instance that has a median request latency >1s.
  - alert: APIHighRequestLatency
    expr: api_http_request_latencies_second{quantile="0.5"} > 1
    for: 10m
    annotations:
      summary: "High request latency on {{ $labels.instance }}"
      description: "{{ $labels.instance }} has a median request latency above 1s (current value: {{ $value }}s)"
```
To manually inspect which alerts are active (pending or firing), navigate to the "Alerts" tab of your Prometheus instance. This will show you the exact label sets for which each defined alert is currently active.
