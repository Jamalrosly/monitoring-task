# Monitoring Task (Prometheus + Grafana)

## Task Description

In this task I installed Prometheus and Grafana on an AWS EC2 Linux instance and monitored system metrics using Node Exporter.
Prometheus collects the metrics and Grafana is used to visualize them in a dashboard.

## Tools Used

* AWS EC2 (Ubuntu)
* Prometheus
* Node Exporter
* Grafana

## Steps Performed

1. Launched a Linux EC2 instance in AWS.
2. Installed Prometheus on the EC2 machine.
3. Installed Node Exporter to collect system metrics like CPU, memory and disk.
4. Configured Prometheus to scrape metrics from Node Exporter.
5. Verified the metrics in Prometheus web UI.
6. Installed Grafana on the same EC2 machine.
7. Connected Prometheus as a data source in Grafana.
8. Imported the **Node Exporter Full Dashboard** to visualize the metrics.

## Access URLs

Prometheus
http://<EC2-Public-IP>:9090

Node Exporter Metrics
http://<EC2-Public-IP>:9100/metrics

Grafana Dashboard
http://<EC2-Public-IP>:3000

## Screenshots

All screenshots of the setup and working dashboard are available inside the **screenshots** folder.

## Result

Prometheus successfully collects system metrics from Node Exporter and Grafana displays them in a monitoring dashboard showing CPU usage, memory usage, disk usage and other system information.
