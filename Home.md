# Welcome to the ecs-pulse wiki!

## What is ecs-pulse?
ecs-pulse is a PYTHON based tool designed to perform data collection against DELL EMC's Elastic Cloud Storage (ECS) platform for the purposes of taking the pulse of an ECS Cluster i.e. monitoring and reporting.  It utilizes REST based API's to gather monitoring information from an ECS cluster and stores it as time-series data in an InfluxDB database which can then be used in monitoring tools such as Grafana. 

ecs-pulse is not intended to be a complete solution but is intended to get users up and running quickly to create their own data collection and monitoring system for ECS.

***
# Introduction
ecs-pulse is a project to help user's of DELL EMC's Elastic Cloud Storage (ECS) product get started with monitoring of the platform using common open source tools such as InfluxDB and Grafana using data that is available in the ECS product. 

This wiki will provide project users with an example of what could be created and is intended to not only get users started with monitoring the platform but also as a learning tool for the ECS Management API.  

This guide shows you how to:

1. Utilize the ECS Management Monitoring API to periodically extract dashboard monitoring data and load that data to InfluxDB
1. Utilize Grafana to use the InfluxDB data store to visually display the collected data

## Project Assumptions
1. This wiki shows how to use InfluxDB and Grafana running in Docker containers on a single VM to demonstrate the usage of the tool and the data.  It is not intended in any way shape or form to represent a production environment for these tools.   
1. This project is based on version 3.2.x of the ECS Management API documented here: 
[http://doc.isilon.com/ECS/3.2/API/index.html](http://doc.isilon.com/ECS/3.2/API/index.html)
1. This project uses PYTHON version 3.7.x
1. This project has been tested with the these versions of:

* InfluxDB - 1.5
* Grafana - 5.1.4
 
# Test Bed Setup and Assumptions
OK, let's get up and running.   The test bed for this project was a basic CentOS 7 VM with the following specifications:

1. 16 GB Memory, 4 Virtual CPUs, and a 100GB Disk. 
1. CentOS 7 (Build 1708)
1. We will run InfluxDB and Grafana as Docker containers on a single VM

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

### InfluxDB
`docker pull influxdb`

### Grafana
`docker pull grafana/grafana`

These commands will result in 2 images being stored locally on our CentOS VM. You can use the following docker command to validate the images:

`docker images`

## Create and prepare an InfluxDB Container
Please see the following link for official setup instructions for running InfluxDB as a docker container:

[https://docs.docker.com/samples/library/influxdb/ ](https://docs.docker.com/samples/library/influxdb/ )

This will result in a running accessible container running the InflxuDB time series database. InfluxDB will be the repository for ECS Monitoring Data.  Here is the command used for testing:

`docker run --name ecs-influx -p 8086:8086 -v /home/admin/influxdb/config/influxdb.conf:/etc/influxdb/influxdb.conf:ro -v /home/admin/influxdb/data:/var/lib/influxdb -d influxdb -config /etc/influxdb/influxdb.conf`

What we've done here is use the Docker run command to create a container with a name of "ecs-influx". The container will map it's internal port of 8086 to be accessible on the host machine at the same port location of 8086. This is done using the -p parameter. We are using the -d parameter to launch the container as a daemon so it runs in the background. We are also using the -v parameter to map directory locations on the host VM to container locations for the database and configuration files.  Finally, we are going to use our influxdb image that we just downloaded as the basis for the container.

Note: This command assumes that you have your `influxdb.conf` created and staged in directory `/home/admin/influxdb/config` BEFORE you run the command.  See Influx documentation for details.  

### Validate InfluxDB is up running
There is a few ways to validate InfluxDB.  You can use the built in API to show a list of databases as follows:

`curl http://localhost:8086/query?q=show+databases`

default credentials: `root/root`

You can use Chronograf available here: 

[https://www.influxdata.com/time-series-platform/chronograf/](https://www.influxdata.com/time-series-platform/chronograf/)

Easy to install and run GUI interface for InfluxDB.  

### Create an InfluxDB Database To Store ECS Monitoring Data
`curl -i -XPOST http://localhost:8086/query --data-urlencode "q=CREATE DATABASE ecsdatacollection"`

> _**Note: The default configuration looks for this database but you can alter that configuration and go with a different database.  ALSO: The tool will check for the configured database upon startup and if it does NOT exist it will create it in case you forget.**_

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

# ecs-pulse Setup and Configuration
Now that you have your InfluxDB and Grafana servers up and running lets install and configure ecs-pulse.  

Pre-requisites
1. Python 3.7.x
1. Python modules:
- requests
- influxdb
- logging
1. InfluxDB Server
1. Grafana Server
1. InfluxDB Database Created

## Steps
1. Ensure Python and required modules are installed via pip
Note: CentOS 7 uses Python 2.7.x as a default but this script requires 3.7.x so you'll need to update CentOS 7 to use 3.7 or go with another distribution
1. Clone this project to the machine that it will run on.  For testing use the same machine as the running Docker containers for InfluxDB and Grafana.  When the project is cloned the root directory will contain the following sub-directories:

- configuration
- ecs
- grafana
- influx
- logger
- logstash

1. Enter the "configuration" directory and edit the following file to configure the settings for the tool such as the ECS and InfluxDB connection information: `ecs_pulse_config.json`
1. Run the ecs-pulse.py Python script in the root directory and check the log file created.  For example, `python ecs-pulse.py`
1. Create an InfluxDB based datasource in the Grafana application named "ecsapidata32"
1. Import the following Grafana dashboards into the Grafana application from the "grafana" directory of the project

### Configuration Details
See the following for configuration details: 

[https://github.com/OohDark30/ecs-pulse/blob/master/configuration/README.md](https://github.com/OohDark30/ecs-pulse/blob/master/configuration/README.md)


