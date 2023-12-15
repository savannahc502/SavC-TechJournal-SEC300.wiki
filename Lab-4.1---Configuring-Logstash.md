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


***
# Step 2: Basic File Parsing with Logstash

***
# Step 3: Indexing the Data into Elasticsearch
