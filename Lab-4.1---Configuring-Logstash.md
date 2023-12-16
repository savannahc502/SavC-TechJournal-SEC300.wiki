Some material is copied from my notes, textbooks, online sources, and Champlain College's materials. **Copying from this or any of my wikis is discouraged due to your risk of committing plagiarism and copyright issues.** 

***

* [Logging in and Starting Services](https://github.com/savannahc502/SavC-TechJournal-SEC300/wiki/Lab-2---ElasticSearch-Queries#prelab)

***

# Lab Prep: Stopping the Services and Adding Memory

Stopping Services: 
```
sudo systemctl stop filebeat
sudo systemctl stop metricbeat
sudo systemctl stop logstash
```

Add More Memory (After Stopping Services) 
* Power off/Stop the server
* From the AWS Console - Change the Instance Type to t2-Large
  - Actions > Instance Settings > Change Instance Type
* Restart the server/instance

***
# Step 1: Configuring a Basic Pipeline 

Logstash pipelines have to have an input and output, and optionally can have a filter. The input consume data from a source, the filters modify the data, and the output writes the data to a destination. 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/3497c0ca-379b-4f9e-acba-a30d7207dc76)

Run the two commands and wait for the message "Pipeline Started-The stdin plugin is now waiting for input" or "Successfully started API Endpoint"
```
cd /usr/share/logstash
bin/logstash -e 'input { stdin { } } output { stdout {} }'
```

* Then, enter `hello world` at the command prompt. 
  - Logstash adds timestamp and IP address information to the message. 
* Exit Logstash by issuing a CTRL-D command in the shell where Logstash is running.

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/04ff5629-2558-4952-9ef4-30cd8e289c5d)

***
# Step 2: Basic File Parsing with Logstash

```
cd /root or /home/user 
wget https://download.elastic.co/demos/logstash/gettingstarted/logstash-tutorial.log.gz
```

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/c98e480f-da95-438a-952f-836443b029ae)
* Have to gunzip the file after to decompress it

Create the file first-pipeline.conf in the /usr/share/logstash directory with the following: 
```
input {
    beats {
        port => "5044"
    }
}
# The filter part of this file is commented out to indicate that it is
# optional.
# filter {
#
# }
output {
    stdout { codec => rubydebug }
}
```

Test the configuration: 
`bin/logstash -f first-pipeline.conf --config.test_and_exit`

### Configure Filebeat to send Test Log to Logstash

Open a new terminal window (we will want Filebeat and Logstash in separate Windows)
* Create a new file in /etc/filebeat called test-filebeat.yml  with the following lines. Make sure paths points to the example Apache log file, logstash-tutorial.log, that you downloaded earlier 
```
filebeat.inputs:
- type: log
  paths:
    - /path/to/file/logstash-tutorial.log 
output.logstash:
  hosts: ["your_server_IP:5044"]
```

Run this command to test the configuration in the logstash terminal: 
`bin/logstash -f first-pipeline.conf --config.reload.automatic`


Once logstash starts, in the filebeat terminal, run: `sudo filebeat -e -c test-filebeat.yml -d "publish"`

If successful, a series of events will be written to the console. 

### Parsing Web Logs with the Grok Filter Plugin

Edit the `first-pipeline.conf` filter file section with: 
```
filter {
    grok {
        match => { "message" => "%{COMBINEDAPACHELOG}"}
    }
}
```

Run this on filebeat: `sudo rm -rf /var/lib/filebeat/registry`

Start Logstash and then Restart Filebeat: `sudo filebeat -e -c test-filebeat.yml -d "publish"`

GEOIP Filter: 

Edit the `first-pipeline.conf` filter file section with: 
```
 geoip {
        source => "clientip"
    }
```

Run this on filebeat: `sudo rm -rf /var/lib/filebeat/registry`

Start Logstash and then Restart Filebeat: `sudo filebeat -e -c test-filebeat.yml -d "publish"`

***
# Step 3: Indexing the Data into Elasticsearch

Edit the `first-pipeline.conf` filter file section with: 
```
output {
    elasticsearch {
        hosts => [ "your_ip:9200" ]
        index => "%{[@metadata][beat]}-%{[@metadata][version]}"
    }
}
```

Run this on filebeat: `sudo rm -rf /var/lib/filebeat/registry`

Start Logstash and then Restart Filebeat: `sudo filebeat -e -c test-filebeat.yml -d "publish"`


Test the pipeline: 
* `curl -XGET 'your_server_ip:9200/your_filebeat_index/_search?pretty&q=clientip:83.149.9.216'`
  * To see a list of available indexes, use this query: curl 'your_ip:9200/_cat/indices?v'.

