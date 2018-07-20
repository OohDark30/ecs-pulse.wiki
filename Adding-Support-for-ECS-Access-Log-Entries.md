# Introduction
The ECS Monitoring APIs provide a wealth of information on the ECS product.  Using ecs-pulse you can get going pulling this data from ECS, storing it in InfluxDB, and then using it in Grafana to create some great details on ECS status.

However, ECS also generates detailed data access logs that record transaction level detailed information that can also be used to do some pretty cool analysis at the namespace, bucket, and user level.  These logs contain details on each transaction including duration of the transaction, number of bytes uploaded or downloaded, HTTP method, HTTP response code, namespace, bucket, user, etc.

You can work with your ECS subject matter expert to tweak ECS to starting "pushing" these data access log entries for parsing and loading to a data store.

This section describes how to use Logstash and ElasticSearch to receive and process these SYSLOG entries and then store them in ElasticSearch for use in Grafana

## Assumptions
1. We'll use the same VM that InfluxDB and Grafana is running on for demonstration purposes
1. We are using the following versions of Logstash and ElasticSearch for the setup:

* Logstash - 6.3
* Elasticsearch - 6.3

## Setup Docker Containers
Log into your Docker account and grab the latest Docker Images For the Elasticsearch and Logstash.

Open a terminal on your CentOS 7 VM and use the following Docker command to login to Docker with your account:

`docker login`

You'll be prompted for your account id and password. Once authenticated you'll be able to grab some images for our setup.

### Elasticsearch

`docker pull elasticsearch`

### Logstash

`docker pull logstash`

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

[https://github.com/OohDark30/ecs-pulse/blob/master/logstash/logstash.conf](https://github.com/OohDark30/ecs-pulse/blob/master/logstash/logstash.conf)