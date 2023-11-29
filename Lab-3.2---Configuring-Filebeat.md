Some material is copied from my notes, textbooks, online sources, and Champlain College's materials. **Copying from this or any of my wikis is discouraged due to your risk of committing plagiarism and copyright issues.** 

***

* [Logging in and Starting Services](https://github.com/savannahc502/SavC-TechJournal-SEC300/wiki/Lab-2---ElasticSearch-Queries#prelab)

***

Installing FileBeat
* `sudo apt-get install filebeat`

***

Configuring Filebeat
* `cd /etc/filebeat`
* `sudo micro filebeat.yml`
  - In the Kibana section
    - uncomment hosts
    - change localhost to the IP of your ELK server (delete the word localhost and replace with IP)
  - In the Output-Elasticsearch section
    - change localhost to the IP of your ELK server
  - Make sure to leave the original indenting intact
* "Filebeat also uses modules. In this case, the modules will identify and send to data from logs for different services. In our lab, we will again use "system" which sends "system" logs from /var/log including auth.log and syslog. And "apache" which sends the Apache log data from /var/log/apache2"
  - `sudo filebeat modules list` will show all the supported modules. You should see that "system" is enabled by default
  - `sudo filebeat modules enable apache` will also enable the Apache module. Do this for system too. 
* `sudo filebeat test config -e` shows you config info and output should end with "Config OK"
* Use filebeat "setup" command to load the recommended index template for writing to Elasticsearch and deploy the sample dashboards for visualizing the data in Kibana.
  - `sudo filebeat setup -e` (may take a while and should complete without errors)

***
Starting Filebeat
* Doublecheck that elasticsearch, logstash, and kibana are all running
* Start filebeat: `sudo service filebeat start`
* In the side navigation of kibana, click Discover. To see filebeat data, make sure the predefined filebeat-* index pattern is selected. You should see logs from the Filebeat Agent showing up.

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/96445ffb-ee98-41a9-9e45-45e8b821807b)
* Using this filter to search for the apache logs from my browser connections based on my workstation IP 