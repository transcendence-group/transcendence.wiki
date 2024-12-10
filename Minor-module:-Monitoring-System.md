# Subject description
In this minor module, the objective is to set up a comprehensive monitoring system using Prometheus and Grafana. Key features and goals include:
* Deploy Prometheus as the monitoring and alerting toolkit to collect metrics and monitor the health and performance of various system components.
* Configure data exporters and integrations to capture metrics from different services, databases, and infrastructure components.
* Create custom dashboards and visualizations using Grafana to provide realtime insights into system metrics and performance.
* Set up alerting rules in Prometheus to proactively detect and respond to critical issues and anomalies.
* Ensure proper data retention and storage strategies for historical metrics data.
* Implement secure authentication and access control mechanisms for Grafana to protect sensitive monitoring data.
This minor module aims to establish a robust monitoring infrastructure using Prometheus and Grafana , enabling real-time visibility into system metrics and proactive issue detection for improved system performance and reliability.


# Related containers
* Prometheus
* Grafana

# Module description
### Prometheus
**Prometheus** is a monitoring system that reads data from services, stores them, and can send alerts in case an error happens.

Prometheus collects the following main types of metrics:

1. **Counters**:  
   - Monotonic values that only increase or reset to zero.  
   - Example: Total requests served (`http_requests_total`).

2. **Gauges**:  
   - Values that can go up or down over time.  
   - Example: Current memory usage (`memory_usage_bytes`).

3. **Histograms**:  
   - Track the distribution of observed values by categorizing them into predefined **buckets**.  
   - Example: Request durations categorized as `<0.1s`, `<0.5s`, `<1s`, etc.  
   - Metrics include:
     - Count of requests in each bucket (e.g., `http_request_duration_seconds_bucket`).
     - Total count (`_count`) and sum (`_sum`) of all observations.

4. **Summaries**:  
   - Calculate **quantiles** (e.g., median, 95th percentile) of observed values.  
   - Example: Track the 95th percentile of response times for latency metrics.  
   - Metrics include:
     - `_count` (total number of observations).
     - `_sum` (total sum of observed values).  
   - Unlike histograms, bucket boundaries are not predefined but dynamically calculated.  

**Exposing** to Prometheus means making metrics available via an HTTP endpoint (e.g., /metrics) in a specific text-based format that Prometheus can scrape. _Exposing does not mean sending any info_: just making it available at the endpoint do Prometheus can scrape it.


### Grafana
**Grafana** reads info from prometheus and can show charts, graphs, statistics, etc.

### How the module works
Each container of the project that will be monitored by Prometheus should **expose** an endpoint that will be read by Prometheus. To achieve that, most of the containers will need to use specific libraries to collect the metrics, and Prometheus Client that will expose these data to the Prometheus container. Then the data will be read from Prometheus by Grafana and visualized

**Prometheus is a separate container.** It collects data from multiple containers (TBD).  
**Grafana is a separate container.** It doesn't interact with anything except Prometheus.

What exact data will Prometheus collect is TBD until the whole microservice architecture of the project is finalized.

### Some data that Prometheus can collect:
1. Player activity metrics:
    - Number of active players (per platform)
    - Number of completed games from all time
    - Number of ongoing matches
    - Number of messages stored from all time
2. Game performance metrics
    - Game response times
    - Game latency (ping)
    - Game events per second
    - CPU/mem/etc for backend services
3. Error Metrics
    - Number of failed game attempts (any reason)
    - Error rate of teh backend services
    - number of 5xx errors from all time
4. Database metrics:
    - Database queries per second
    - Database query response times
    - Database connections
5. Microservice Communication Metrics
    - API call latency
    - API request/response counts
6. Container/Infrastructure Metrics (if using containers or cloud)
    - Container CPU and memory usage
    - Container restarts
7. Custom Application-Specific Metrics
    - Match duration

### Prometheus alerts
Alerts in Prometheus are rules that evaluate metrics against defined conditions (such as thresholds) to trigger notifications when certain criteria are met.

* Alerting Rules: You define these rules in Prometheus configuration, specifying conditions (e.g., "if CPU usage > 80% for 5 minutes").
* Alerting Evaluation: Prometheus continuously evaluates these rules based on the time-series data it collects.
* Alert Notifications: When an alert condition is triggered, Prometheus can send notifications to external systems (e.g., Alertmanager) via configured channels like email, Slack, or webhooks.
