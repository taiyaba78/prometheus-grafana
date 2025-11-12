This project was about building a complete monitoring and visualization system using Flask, Prometheus, Node Exporter, Grafana, and Nginx — all deployed on an AWS EC2 Ubuntu instance.

The main goal was to monitor both application-level and system-level metrics in real time and display them visually in Grafana dashboards.

⚙️ Working Explanation (Step-by-Step):

Flask Application (App Layer):

A simple Flask web application was created and hosted on the EC2 instance.

It had two endpoints:

/ → displayed a simple web page.

/metrics → exposed custom metrics in Prometheus format.

Every time someone accessed the web page, a counter metric (app_requests_total) increased.

This allowed Prometheus to track how many users visited the app.

Nginx (Reverse Proxy):

Nginx acted as a reverse proxy between users and the Flask app.

It received requests on port 80 and forwarded them internally to the Flask app running on port 5000.

This setup improved security and performance and made the app accessible via a clean URL (http://<EC2-public-IP>/).

Node Exporter (System Metrics Collector):

Node Exporter was installed to collect system-level metrics from the EC2 instance — like CPU usage, memory, disk, and network stats.

It exposed these metrics on port 9100, which Prometheus could scrape.

Prometheus (Metrics Storage & Collection):

Prometheus acted as the monitoring and storage tool.

It continuously scraped metrics from:

Flask app (localhost:5000/metrics)

Node Exporter (localhost:9100/metrics)

These metrics were stored in Prometheus’s internal time-series database for analysis.

Grafana (Visualization Tool):

Grafana was used to visualize all collected metrics through interactive dashboards.

Prometheus was added as a data source in Grafana.

Custom panels and dashboards were created to show:

Application requests (from Flask metrics)

System performance (from Node Exporter metrics)
