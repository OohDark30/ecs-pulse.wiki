# Introduction
The ECS Monitoring APIs provide a wealth of information on the ECS product.  Using ecs-pulse you can get going pulling this data from ECS, storing it in InfluxDB, and then using it in Grafana to create some great details on ECS status.

However, ECS also generates detailed data access logs that record transaction level detailed information that can also be used to do some pretty cool analysis at the namespace, bucket, and user level.  These logs contain details on each transaction including duration of the transaction, number of bytes uploaded or downloaded, HTTP method, HTTP response code, namespace, bucket, user, etc.

You can work with your ECS subject matter expert to tweak ECS to starting "pushing" these data access log entries for parsing and loading to a data store.

This section describes how to use Logstash and ElasticSearch to receive and process these SYSLOG entries and then store them in ElasticSearch for use in Grafana

