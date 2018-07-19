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
Access Elasticsearch via a browser at http://<ip>:9200

default credentials: elastic/changme

### Management of ElasticSearch Indexed Data
Since Elasticsearch stores the indexed data in it's data store on the VM's local disk we need to make sure we properly groom these indices or over time the local disk will fill up and bury the VM.  There is a Python package called elasticsearch-curator that can be installed on your VM using pip.  This can be used to groom off older Elasticsearch data using a crontab job.