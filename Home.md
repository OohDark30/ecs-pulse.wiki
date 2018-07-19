# Welcome to the ecs-pulse wiki!

## What is ecs-pulse?
ecs-pulse is a PYTHON based tool designed to perform data collection against DELL EMC's Elastic Cloud Storage (ECS) platform for the purposes of taking the pulse of an ECS Cluster i.e. monitoring and reporting.  It utilizes REST based API's to gather monitoring information from an ECS cluster and stores it as time-series data in an Influx database which can then be used in monitoring tools such as Grafana. 

ecs-pulse is not intended to be a complete solution but is intended to get users up and running quickly to create their own data collection and monitoring system for ECS.

***
# Introduction
ECS-PULSE is a project to help user's of DELL EMC's Elastic Cloud Storage (ECS) product get started with monitoring of the platform using common open source tools such as Logstash, InfluxDB, Elasticsearch, and Grafana using data that is available in the ECS product. 

This wiki will provide project users with an example of what could be created and is intended to not only get users started with monitoring the platform but also as a learning tool for the ECS Management API.  

This guide shows you how to:

1. Utilize the ECS Management Monitoring API to periodically extract dashboard monitoring data and load that data to InfluxDB
1. Utilize Logstash to collect ECS data access logs pushed to it by ECS and store that data in ElasticSearch indices
1. Utilize Grafana to use both the InfluxDB and Elasticsearch data stores to visually display the collected data

## Project Assumptions
1. This wiki shows how to use Logstash, Elasticsearch, InfluxDB, and Grafana running in Docker containers on a single VM to demonstrate the usage of the tool and the data.  It is not intended in any way shape or form to represent a production environment for these tools.   
1. This project is based on version 3.2.x of the ECS Management API documented here: 
[http://doc.isilon.com/ECS/3.2/API/index.html](http://doc.isilon.com/ECS/3.2/API/index.html)
1. This project uses PYTHON version 2.7.x
1. This project has been tested with the these versions of:
* Logstash - 6.3
* Elasticsearch - 6.3
* InfluxDB - 1.5
* Grafana - 5.1.4
 
# Test Bed Setup and Assumptions
OK, let's get up and running.   The test bed for this project was a basic CentOS 7 VM with the following specifications:

1. 16 GB Memory, 4 Virtual CPUs, and a 100GB Disk. 
1. CentOS 7 (Build 1708)
1. We will run Elasticsearch, Logstash, InfluxDB, and Grafana as Docker containers on a single VM
1. We will use the built in Docker bridge network for container to container networking within the VM

**Note: **: The environment is Docker and Python so you can go with whatever platform you're comfortable.  We've tested with CentOS 7

# Install Docker on CentOS
1. Once your CentOS 7 VM is up and running install Docker on CentOS 7 log into your VM as a user with sudo or root privileges.
1. Make sure all existing packages are up to date using yum: `sudo yum update -y`
1. See the Official Docker site for CentOS installation here:
[https://docs.docker.com/engine/installation/linux/centos/](https://docs.docker.com/engine/installation/linux/centos/)
1. Follow the install instructions for Docker CE
1. Optional: If you want to add your user to the docker user group so you don't have to enter sudo for every docker command you can do the following:`sudo usermod -aG docker username`

# Setup Your Docker Containers
Let's get our infrastructure components setup.  Log into your Docker account.  If you don't have one head on over to [https://hub.docker.com/](https://hub.docker.com/) and setup an account. 

## Grab the latest Docker Images 
Open a terminal on your CentOS 7 VM and use the following Docker command to login to Docker with your account:

`docker login`

You'll be prompted for your account id and password. Once authenticated you'll be able to grab some images for our setup.

### Elasticsearch
`docker pull elasticsearch`

### Logstash
`docker pull logstash`

### InfluxDB
`docker pull influxdb`

### Grafana
`docker pull grafana/grafana`

These commands will result in 4 images being stored locally on our CentOS VM. You can use the following docker command to validate the images:

`docker images`

## Create an Elasticsearch Container
Now that we have our images we will create a container for our Elasticsearch image. Please see the following link for official setup instructions for running Elasticsearch as a docker container:

[https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html](https://www.elastic.co/guide/en/elasticsearch/reference/current/docker.html)

This will result in a running accessible container running Elasticsearch. Elasticsearch will be the repository for ECS access log data forwarded from Logstash.  Here is the command used for testing:

`docker run --name=ecs-elasticsearch -p 9200:9200 -p 9300:9300 -e "discovery.type=single-node" -d docker.elastic.co/elasticsearch/elasticsearch:6.3.0`

What we've done here is use the Docker run command to create a container with a name of "ecs-elasticsearch". The container will map it's internal ports of 9200 and 9300 to be accessible on the host machine at the same port locations of 9200 and 9300 respectively. This is done using the -p parameter. We are using the -d parameter to launch the container as a daemon so it runs in the background. We are also using the -e parameter to start the container in single node discovery mode for test purposes.  Finally, we are going to use our elasticsearch:6.3.0 image that we just downloaded as the basis for the container.

### Validate Elasticsearch is running
Access Elasticsearch via a browser at: `http://<ip>:9200`

default credentials: `elastic/changme`

### Management of ElasticSearch Indexed Data
Since Elasticsearch stores the indexed data in it's data store on the VM's local disk we need to make sure we properly groom these indices or over time the local disk will fill up and bury the VM.  There is a Python package called elasticsearch-curator that can be installed on your VM using pip.  This can be used to groom off older Elasticsearch data using a crontab job.  You can install elasticsearch-curator as follows:

`sudo pip install elasticsearch-curator`

## Create and prepare an InfluxDB Container
Please see the following link for official setup instructions for running Elasticsearch as a docker container:

[https://docs.docker.com/samples/library/influxdb/ ](https://docs.docker.com/samples/library/influxdb/ )

This will result in a running accessible container running the InflxuDB time series database. InfluxDB will be the repository for ECS Monitoring Data.  Here is the command used for testing:

`docker run --name ecs-influx -p 8086:8086 -v /home/admin/influxdb/config/influxdb.conf:/etc/influxdb/influxdb.conf:ro -v /home/admin/influxdf/data:/var/lib/influxdb -d influxdb -config /etc/influxdb/influxdb.conf`

What we've done here is use the Docker run command to create a container with a name of "ecs-influx". The container will map it's internal port of 8086 to be accessible on the host machine at the same port location of 8600. This is done using the -p parameter. We are using the -d parameter to launch the container as a daemon so it runs in the background. We are also using the -v parameter to map directory locations on the host VM to container locations for the database and configuration files.  Finally, we are going to use our influxdb image that we just downloaded as the basis for the container.

### Validate InfluxDB is up running
There is a few ways to validate InfluxDB.  You can use the built in API to show a list of databases as follows:

`curl http://localhost:8086/query?q=show+databases`

default credentials: `root/root`

You can use Chronograf available here: 

[https://www.influxdata.com/time-series-platform/chronograf/](https://www.influxdata.com/time-series-platform/chronograf/)

Easy to install and run GUI interface for InfluxDB.  

### Create an InfluxDB Database To Store ECS Monitoring Data
`curl -i -XPOST http://localhost:8086/query --data-urlencode "q=CREATE DATABASE ecsdatacollection"`

## Create a Grafana Container
Please see the following link for official setup instructions for running Grafana as a docker container:

[http://docs.grafana.org/installation/docker/ ](http://docs.grafana.org/installation/docker/ )

Here is an example command used for testing to create Docker container using the Grafana image we downloaded:

`docker run --name ecs-grafana -p 3000:3000 -v /home/admin/grafana/grafana-data:/var/lib/grafana -d grafana/grafana`

What we've done here is use the Docker run command to create a container with a name of "ecs-grafana". The container will map it's internal port of 3000 to be accessible on the host machine at the same port location of 3000. This is done using the -p parameter. We are using the -d parameter to launch the container as a daemon so it runs in the background and we are going to use our grafana/grafana image that we just downloaded as the basis for the container. Finally, we are using the -v parameter to mount a host location to a location in the container so that we can access the Grafana data store (Sqllite) database. Please note that we will configure a data-source in the Grafana management portal to point to our Elasticsearch and InfluxDB containers.

### Validate Grafana is up running
Open a browser and enter the following address:

`http://<IP of Grafana host>:3000`

Credentials: `admin/admin`

You should see the main page for Grafana

## Create a Logstash Container
We will use Logstash as a mechanism to process ECS data access log entries forward from one or more ECS cluster(s) using SYSLOG. Logstash will receive these messages, parse them, and store them in an Elasticsearch index. Please see teh following link for offical lsetup instructions for running Logstash in a docker container:

[https://www.elastic.co/guide/en/logstash/current/docker.html](https://www.elastic.co/guide/en/logstash/current/docker.html)

Here is an example command used for testing to create a Docker container using the Logstash image we downloaded:

`docker run --name ecs-logstash -p 514:5000/tcp -p 514:5000/udp  -v /home/admin/logstash/logstash-conf:/usr/share/logstash/config -v /home/admin/logstash/logstash-plugins:/usr/share/logstash/plugins -d docker.elastic.co/logstash/logstash:6.3.0 -f /usr/share/logstash/config/logstash.conf`

What we've done here is use the Docker run command to create a container with a name of "ecs-logstash". We are again using the -v parameter to map host file locations to container file locations for both configurations and plugins.

The container will map it's internal ports of 5000 to be accessible on the host machine at port location of 514 for both TCP and UDP protocols. This is needed so that our Logstash syslog listener can be contacted outside the container. This is done using the -p parameter. We are also using the -d parameter to launch the container as a daemon so it runs in the background and we are going to use our logstash image that we just downloaded as the basis for the container.

We have also added a new parameter to this run command: The -f parameter forces Logstash to use our custom configuration file logstash.conf that is stored on the host in the provided directory. This configuration file is shown in Appendix C.

Note: Pay close attention to your Logstash configuration files and settings.   We used the -v mapping option for the flexibility but ended up storing all the configuration files in there as follows:

`jvm.options`
`log4j2.properties`
`logstash.conf`
`logstash.yml`
`pipelines.yml`
`startup.options`

### Configure Logstash to Process ECS Data Access Logs
Logstash configuration needs careful attention.  The following `logstash.conf` file was used for testing to process ECS Data Access log entries being pushed by an ECS 3.2.x system:

> dd

input {
tcp {
port => 5000
type => syslog
}
udp {
port => 5000
type => syslog
}
}
filter {
grok {
match => { "message" => ["%{TIMESTAMP_ISO8601:timestamp}%{SPACE}%{DATA:request_id}%{SPACE}%{IP:ecs_node}:%{NUMBER:destination_port}%{SPACE}%{IP:client}:%{NUMBER:source_port}%{SPACE}((?<user>[^-]{1}[^\s]*)|-)%{SPACE}%{WORD:method}%{SPACE}((?<namespace>[^-]{1}[^\s]*)|-)%{SPACE}((?<bucket>[^-]{1}[^\s]*)|-)%{SPACE}((?<key>[^-]{1}[^\s]*)|-)%{SPACE}((?<query>[^-]{1}[^\s]*)|-)%{SPACE}HTTP/%{BASE16FLOAT:http_version}%{SPACE}%{NUMBER:response_code:int}%{SPACE}%{NUMBER:duration:int}%{SPACE}(%{NUMBER:upload:int}|-)%{SPACE}(%{NUMBER:download:int}|-)%{SPACE}%{NUMBER:storage_processing:int}"]
}
}
date {
match => [ "timestamp" , "YYYY-MM-dd'T'HH:mm:ss,SSS", "ISO8601" ]
}
}
output {
elasticsearch {
   hosts => ["http://172.17.0.2:9200"]
   index => "ecs-access-index-%{+YYYY.MM.dd}"
   user => "elastic"
   password => "changeme"
}
# --------------------------------------------------------------
# Only enable the following line for debug - Not for production
# --------------------------------------------------------------
#stdout {codec => rubydebug}
}



This configuration will listen for log entries coming in on port 5000 for both TCP and UDP.  It will then parse them using the GROK filter which will strip out the individual field elements.  It will then add them to Elasticsearch in daily indices prefixed with "ecs-access-index-".  Note the Elasticsearch hosts is using a subnet of 172.17.0.x.  This is the docker network.  Of course, your environment may differ.
