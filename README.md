Splunk on ECS with EC2s, Load balancing and auto scaling
========

Splunk is like cloudwatch or cloud trail
It's a siem (security infrastructure and event management)

https://www.splunk.com/en_us/blog/learn/what-splunk-does.html

Here's how you set it up:

========
ECR repo name:

    djbrit4/example

========
# 1. Docker Desktop

Start docker desktop

google a docker compose yaml

Copy it and make sure the image is
    
    splunk/splunk:latest

Set the environment variables:

    ports:
          - "8000:8000"
          - "8088:8088"
          - "8089:8089"

execute this command on it:

    docker compose up -d

========
# 2. ECR

Create an ECR repository. Write the name of it down.

View push commands

The first command will:
Retrieve an authentication token and authenticate your Docker client to your registry. Use the AWS CLI

The second command was skipped because we did the "docker compose up" command and the container is already built by splunk.
This command would have built the container.

The third command tags your image so you can push the image to the repository that you just made. **HOWEVER!**
We want to modify this command.

Instead of it beginning with something like:

    docker tag djbrit4/example:latest

You want to change it to:

    docker tag splunk/splunk:latest

By doing this you ensure that the correct image is pulled.

The fourth command will push the image to your newly created AWS repository

After doing this you should have a copy of splunk inside your ECR repo

========
# 3. ECS Cluster

Create a cluster in ECS

Make sure Fargate is **NOT** enabled

Select: Amazon EC2 instances

Create a new ASG

Select: On Demand Provisioning model

Desired capacity:

    minimum = 1
    maximum = 2

Create a VPC

Select VPC and more then edit it so that there 2 public and 2 private subnets.

Your subnet map could look something like this:

    IPV4 CIDR: 10.123.0.0/16
    public  1: 10.123.1.0/24
    public  2: 10.123.2.0/24
    private 1: 10.123.11.0/24
    private 2: 10.123.12.0/24

Create a security group
Expose port 8000 for http to your desired IP(s) for TCP

Click create on the cluster

========
# 3. ECS Task Definition

Create a task definition in ECS

Select Amazon EC2 instances, not Fargate

You will need this execution role active in IAM 
![alt text](execution-role-iam.png)

Task role should be:

    ecsTaskExecutionRole

Name your container

add port mappings

    ports:
          - "8000:8000" # Splunk Web UI
          - "8088:8088" # HEC (HTTP Event Collector)
          - "8089:8089" # Management port

add environment variables

        environment:
          SPLUNK_PASSWORD: our_secure_lizzo2
          SPLUNK_START_ARGS: --accept-license
          SPLUNK_GENERAL_TERMS: --accept-sgt-current-at-splunk-com

Create task definition

========
# 4. Service

Click create service from the deploy dropdown

make sure your vpc is selected

select only your public subnets (deselect your private ones)

check to make sure your security group is the only one selected

create a new load balancer

new listener & target group for port 80

service autoscaling:

    min: 1, max: 2

name the policy

    ECS service metric = Average CPU Utilization

leave at defaults: *you must type in*
    Target value,
    Scale-out cooldown period,
    Scale-in cooldown period

Create your service

# 5. Web

Visit your "website" by doing the following:

1. go to EC2
2. go to Load Balancers
3. click on your load balancer
4. find your dns name
5. paste it into a new browser tab
6. username=admin password='whatever you put in the docker-compose.yaml'
7. **Profit!**