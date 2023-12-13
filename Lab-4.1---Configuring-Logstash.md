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
* Restart the server/instance

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/9d78687c-b693-491d-9df5-e9673de4ddab)


***
# Step 1: Configuring a Basic Pipeline 

***
# Step 2: Basic File Parsing with Logstash

***
# Step 3: Indexing the Data into Elasticsearch
