Some material may be copied from my notes, textbooks, online sources, and Champlain College's materials. **Copying from this or any of my wikis is discouraged due to your risk of committing plagiarism and copyright issues.** 

***
What is AWS? 
* "Amazon Web Services, Inc. is a subsidiary of Amazon that provides on-demand cloud computing platforms and APIs to individuals, companies, and governments, on a metered, pay-as-you-go basis. Clients will often use this in combination with autoscaling" [Wiki](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwi4sea6mrOCAxX7jokEHdajB-gQmhN6BAhYEAI&url=https%3A%2F%2Fen.wikipedia.org%2Fwiki%2FAmazon_Web_Services&usg=AOvVaw2HqaaMZaOPSziSWVbmvNOg&opi=89978449)
  * What is meant by API?
    - API stands for Application Programming Interface. In the context of APIs, the word Application refers to any software with a distinct function. Interface can be thought of as a contract of service between two applications. This contract defines how the two communicate with each other using requests and responses. [AWS](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjOq6LGmrOCAxWLm4kEHeDLCbsQFnoECCEQAw&url=https%3A%2F%2Faws.amazon.com%2Fwhat-is%2Fapi%2F&usg=AOvVaw1T5CJ0AgAmkFhgnCbhkhZA&opi=89978449)
* For the AWS Canvas Login, go to: https://awsacademy.instructure.com/login/canvas

*** 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/af5d2f5f-b35c-46f8-8ef8-adbc0bf67aa8)
* Go to Modules- Learner Lab
* Click Start Lab and wait a few minutes as it loads
* The AWS Console icon above the terminal window will turn from Yellow to Green once the environment is running (a few minutes)
  - Click the AWS icon with the green dot to launch the AWS Console.

*** 

Launching a Ubuntu Server
* Use the Services search bar and search for “EC2”
* Click EC2 to get to the EC2 Dashboard
* Click on the Instances-Instances Menu on the left pane
* Click the Orange “Launch Instances” on the Right
* On the “Launch an Instance” screen
  - Name your server “your_name ELK Server”
  - Select Quick Start Ubuntu as the OS Image
  - Select t2.medium as the Instance Type

Important: Key Pair (login)
* Choose “Create new key pair”
* Key pair name: yourname-elk-key
* Type: RSA
* Format: .pem

Click Create Key Pair and it should Download to your computer
* This file is like a password - you will need access to it to log into your
server- please keep track of it!

Network Settings:
* Create security group
* Check Allow SSH Traffic from anywhere 0.0.0.0/0
* Check Allow HTTPS Traffic from Internet
* Check Allow HTTP Traffic From Internet
* Leave defaults for “Configure Storage” and Advanced Details”
* Configure Storage - update to 30GB
* You should be all set - and can go when and click Launch Instance

At this point, you should get a green screen showing the instance was launched. -- It will take a few minutes before it is accessible
* Click on “View All instances” To monitor progress
* When you see that it is “Running” you can move on to Step 3!

***
SSH to your server: ssh -i your-key-pair.pem ubuntu@your-instance-public-ip
* ubuntu is the default user for AWS Ubuntu instances
* Replace "your-key-pair.pem" with the path to your private key file, and "your-instance-public-ip" with the public IP address or public DNS name of your EC2 instance.

Update Security Group (aka firewall) for Elastic
* Final prep step - in the AWS EC2 Console - find the security group attached to your instances
  * Update the security group to allow the Elasticsearch and Kibana ports
  * Edit Inbound Rules for the Security Group assigned to your ubuntu Server
  * Add Custom TCP port 5601 with source Any IPv4 (this is Kibana)
  * Add Custom TCP port 9200 with source Any IPv4 (this is Elasticsearch)

*** 
Building the ELK Stack

* wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
* sudo apt-get update
* sudo apt-get install apt-transport-https
* echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list
* echo "deb https://artifacts.elastic.co/packages/oss-7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list
* sudo apt-get update
* sudo apt-get install elasticsearch

```
Downloading Micro
* sudo apt-get micro 
```

Continue Building the ELK Stack
* sudo micro /etc/elasticsearch/elasticsearch.yml
  * network.host: "<PrivateIP>"
  * http.port:9200
  * cluster.initial_master_nodes: ["<PrivateIP>"]
* sudo service elasticsearch start
* curl http://your_private_ip:9200

Should see something like:
```
{
"name" : "ip-172-31-10-207",
"cluster_name" : "elasticsearch",
"cluster_uuid" : "bzFHfhcoTAKCH-Niq6_GEA",
"version" : {
"number" : "7.1.1",
"build_flavor" : "default",
"build_type" : "deb",
"build_hash" : "7a013de",
"build_date" : "2019-05-23T14:04:00.380842Z",
"build_snapshot" : false,
"lucene_version" : "8.0.0",
"minimum_wire_compatibility_version" : "6.8.0",
"minimum_index_compatibility_version" : "6.0.0-beta1"
},
"tagline" : "You Know, for Search"
}
```

***
Installing Logstash
* sudo apt-get install default-jre

Verify Java:
* java -version

Output: 
```
openjdk version "11.0.20" 2023-07-18
OpenJDK Runtime Environment (build
11.0.20+8-post-Ubuntu-1ubuntu122.04)
OpenJDK 64-Bit Server VM (build
11.0.20+8-post-Ubuntu-1ubuntu122.04, mixed mode, sharing)
```

* sudo apt-get install logstash

***
Create a Data Pipeline
* Find sample data to send data from logstash to elasticsearch 
  - In this lab a link from Adam's GitHub was provided
Make a directory for your data
* mkdir /logstash
  * cd into that directory
* cd /logstash
* Use wget to download the data to that directory
* Change owner/group of that directory to the “logstash” user
* sudo chown -R logstash /logstash
* sudo chgrp -R logstash /logstash

Create Logstash Configuration File
* sudo micro /etc/logstash/conf.d/apache-01.conf
* MA
* Put into file: 
```
input {
file {
path => "your_data_file"
start_position => "beginning"
sincedb_path => "/dev/null"
}
}
filter {
grok {
match => { "message" => "%{COMBINEDAPACHELOG}" }
}
date {
match => [ "timestamp" , "dd/MMM/yyyy:HH:mm:ss Z" ]
}
geoip {
source => "clientip"
}
}
output {
elasticsearch {
#stdout {}
hosts => ["your_private_ip:9200"]
}
}
```

***
Test Configuration File
* sudo /usr/share/logstash/bin/logstash --config.test_and_exit -f /etc/logstash/conf.d/apache-01.conf

***
Start Logstash 
* sudo service logstash start
* curl http://your_private_ip:9200/_cat/indices?v

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/7506dcba-63e0-4a18-b795-2c2c10757573)
* Should get output like this
* If the “doc.count” is zero, wait a few minutes and check again as it can take a bit for the data to
be indexed
  * Otherwise, issue with file
  * `Make sure it has a similar syntax to the above example -- the other log will be a default that you cannot use`
* Test with curl http://172.31.83.57:9200/your_index/_search?pretty=true

***
Install Kibana
* sudo apt-get install kibana
* sudo micro /etc/kibana/kibana.yml
  - server.port: 5601
  - server.host: '<YourPrivateIP>'
  - elasticsearch.hosts: ["http://<YourPrivateIP>:9200"]
* sudo service kibana start
* Open up Kibana in your laptop browser with: http://Public_IP_of_Ubuntu:5601. You will be presented with the Kibana home page
  - Add an Index Pattern to display to Logstash Index
  - Go to Stack Management → Kibana -> Index Patterns - select “Create Index Pattern”
  - Enter “logstash-*” as the index pattern, and in the next step select @timestamp as your Time
Filter field. > Create index pattern

Use Kibana to query data
* In the Navigation Menu (3 lines) Go to the Analytics- Discover tab
* Use the time filter in the Upper Right to find a time window that includes the Apache Log data.
* Use the search bar