Some material is copied from my notes, textbooks, online sources, and Champlain College's materials. **Copying from this or any of my wikis is discouraged due to your risk of committing plagiarism and copyright issues.** 

***

"Metricbeat is a lightweight shipper that you can install on your servers to periodically collect metrics from the operating system and from services running on the server. Metricbeat takes the metrics and statistics that it collects and ships them to the output that you specify, such as  Logstash - or as we will do in this lab, directly to Elasticsearch.

Specifically, we will have Metricbeat ship metrics from System and Apache to Elasticsearch and then we can view in Kibana." 

***

Pre-Lab: Apache installation
* [Logging in and Starting Services](https://github.com/savannahc502/SavC-TechJournal-SEC300/wiki/Lab-2---ElasticSearch-Queries#prelab)
* `sudo apt-get update`
* `sudo apt-get install apache2`
* `sudo systemctl start apache2`
* `sudo systemctl status apache2` > should be running and active
  - Browse to your server on port 80 - you should see the default Apache page
  - http://Public_IP_of_Ubuntu:80

Pre-Lab: Checking Settings 
* `sudo timedatectl` > edit if incorrect 
  -  `sudo timedatectl set-timezone America/New_York`

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/4c8b2feb-6406-4aae-ac63-3b2fb2e9c9d6)

***

Install metricbeats: 
* `sudo apt-get install metricbeat`

Configure metricbeats: 
* `cd /etc/metricbeat`
* `sudo micro metricbeat.yml`
  - In the Kibana section
    - uncomment hosts
    - change localhost to the IP of your ELK server (delete the word localhost and replace with IP)
  - In the Output-Elasticsearch section
    - change localhost to the IP of your ELK server
* `sudo metricbeat modules list|more` will show all the supported modules. You should see that "system" is enabled by default
* `sudo metricbeat modules enable apache` will also enable the Apache module
* `sudo metricbeat test config -e` shows you config info and output should end with "Config OK"
* Use Metricbeat "setup" command to load the recommended index template for writing to Elasticsearch and deploy the sample dashboards for visualizing the data in Kibana.
  - `sudo metricbeat setup -e` (may take a while and should complete without errors)

File Configuration: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/7f7e3910-399d-4b45-bba8-6a11693ade8b)

***

Starting metricbeats: 
* Doublecheck that elasticsearch, logstash, and kibana are all running
* Start metricbeat: `sudo service metricbeat start`
* In the side navigation of kibana, click Discover. To see Metricbeat data, make sure the predefined metricbeat-* index pattern is selected. You should see logs from the Metricbeat Agent showing up.
* In the Dashboard section: 
  * [Metricbeat System] Overview ECS - should provide an overview of the system status
  * [Metricbeat Apache] Overview ECS - it provides info on Apache

***

Metricbeat Analysis

In the Discover section, you can set filters for different fields, such as the service.type: 
* `service.type: system`
* `service.type: apache`