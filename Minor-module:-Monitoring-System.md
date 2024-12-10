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

**Prometheus** is a monitoring system that reads data from services, stores them, and can send alerts in case an error happens.  
**Grafana** reads info form prometheus and can show charts, graphs, statistics, etc.

Each container of the project that will be monitored by Prometheus should "expose" an endpoint that will be read by Prometheus. To achieve that, most of the containers will need to use specific libraries to collect the metrics, and Prometheus Client that will expose these data to the Prometheus container.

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

