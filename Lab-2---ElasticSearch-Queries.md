Some material is copied from my notes, textbooks, online sources, and Champlain College's materials. **Copying from this or any of my wikis is discouraged due to your risk of committing plagiarism and copyright issues.** 

***
## PreLab:
* Launch the AWS Academy Learner Lab https://awsacademy.instructure.com/login/canvas
* SSH to your server: ssh -i your-key-pair.pem ubuntu@your-instance-public-ip
  - Replace "your-key-pair.pem" with the path to your private key file, and "your-instance-public-ip" with the public IP address or public DNS name of your EC2 instance.
* The Public IPv4 address will change every new session
* When next login your system make sure to start everything again > Start in this order: Elasticsearch, Logstash, Kibana > `sudo service insertservicename start`
  - `sudo service insertservicename status` to check if it is running
  - Check Kibana with: http://Public_IP_of_Ubuntu:5601.

***

## Step 1: Using API to create Indices and Add Documents

Indexing is the process of adding data to Elasticsearch. This is because when you feed data into Elasticsearch the data is placed into [Apache Lucene](https://lucene.apache.org/core/)
* View the current indexes in your Elasticsearch installation: `curl -XGET 'localhost:9200/_cat/indices?v`
* We will use curl as in the following examples to create HTTP packets to send POSTS and PUTS to Elasticsearch service

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/1b3781aa-abb0-4811-8708-67ff50bf3796)

> Create “app” index and add the user John with id=4
1. Replace localhost with the Private IP of your server
1. -H specifies a HTTP Header, in this case setting the content-type to json
1. -d is the "body" of the message, which you should remember from studying HTTP contains parameters and values sent to the server.
1. Uses PUT as the id is specified
1. “app” is the index which will be created if it does not exist
1. “users” is the Type of document


![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/0fb847a8-c79a-4fe2-97c7-864ad9ff2dad)

> Create the “logs” index and add an entry for a log in by John
1. Again, replace localhost with the Private IP of your server
1. -H specifies a HTTP Header, in this case setting the content-type to json
1. -d is the "body" of the message, which you should remember from studying HTTP contains parameters and values sent to the server.
1. Uses POST as it should auto-assign an id
1. “logs” is the index which will be created if it does not exist
1. “my_app” is the Type of document

***

Use `curl -XGET 'localhost:9200/_cat/indices?v` and the _app_ and _logs_ indices should be present now. Next, we will add more documents to the “app” index and add 2 more entries into the “log” index for the 2 users. 
* Repeat the process with john, except make sure to change the id number (N) in both the URL and the JSON doc when using PUT or it will overwrite the current John entry
  - localhost:9200/app/users/N  > where N is the id you want to use

Here is the one for Jane #5: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/5d21bc4d-4bc7-4602-8a2b-d517be5885b9)

Here is the one for Jason #6: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/f743f67b-7023-4a6e-85f2-f6d2ceadfa0d)

Now, we add 2 more entries into the “log” index for the 2 users Jane and Jason (the second one we did for John): 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/be29c3ee-5062-4562-b8fe-43e148c1ebfa)

***
## Step 2: Elasticsearch API Queries

Now that the data is indexed in Elasticsearch,  can start searching and analyzing it. The simplest query is to fetch items with a URI Search. 
* `curl -XGET 'localhost:9200/app/users/4?pretty'` to retrieve the doc for id 4
```
command: 
curl -XGET '172.31.92.188:9200/app/users/4?pretty'

output:
{
  "_index" : "app",
  "_type" : "users",
  "_id" : "4",
  "_version" : 1,
  "_seq_no" : 0,
  "_primary_term" : 1,
  "found" : true,
  "_source" : {
    "id" : 4,
    "username" : "john",
    "last_login" : "2023-01-25 12:34:56"
  }
}
```
* The fields starting with an underscore are all meta fields of the result. The _source object is the original document that was indexed.

***

Use GET to do searches by calling the _search API endpoint with the “q” parameter. The following will return documents that include the keyword “logged” > `curl -XGET '172.31.92.188:9200/_search?q=logged'`
```
output:

{"took":83,"timed_out":false,"_shards":{"total":9,"successful":9,"skipped":0,"failed":0},"hits":{"total":{"value":2,"relation":"eq"},"max_score":0.4471386,"hits":[{"_index":"logs","_type":"my_app","_id":"FPke1YsBg4tcXLSXQRx_","_score":0.4471386,"_source":
{
"timestamp": "2023-01-24 12:34:56",
"message": "User logged in",
"user_id": 4,
"admin": false
}
},{"_index":"logs","_type":"my_app","_id":"Ffkp1YsBg4tcXLSXaxyZ","_score":0.4471386,"_source":
{
"timestamp": "2023-01-24 12:34:56",
"message": "User logged out",
"user_id": 5,
"admin": false
}
}]}}
```
* The search above is known as a URI Search, and is the simplest way to query Elasticsearch. By providing only a word, ES will search all of the fields of all the documents for that word. 
* The result contains a number of extra fields that describe both the search and the result. Here’s a quick rundown:
  * took: The time in milliseconds the search took
  * timed_out: If the search timed out
  * _shards: The number of Lucene shards searched, and their success and failure rates
  * hits: The actual results, along with meta information for the results

***
`curl -XGET '172.16.252.129:9200/_search?q=username:john&pretty'`
* Note: using &pretty will present the output in more human readable format.  Important for more complex queries later on

Other Examples:
* username:john – Looks for documents where the username field is equal to “john”
* john* – Looks for documents that contain terms that start with john and is followed by zero or more characters such as “john,” “johnb,” and “johnson”
* john? – Looks for documents that contain terms that start with john followed by only one character. Matches “johnb” and “johns” but not “john.”

***
My own queries: 

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/cceeeab0-5c33-4aa6-b8fd-1bd6cb4a35c9)

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/e100f9c6-30a3-4db9-bd80-440ac027708b)

***

## Step 3: Elasticsearch Query DSL

In addition to URI Searches, Elasticsearch also provides a request body search with a Query DSL for more advanced searches. There is a wide array of options available in these kinds of searches, and can mix and match different options to get results.
* Query DSL contains two kinds of clauses:
  * leaf query clauses that look for a value in a specific field, and
  * compound query clauses (which might contain one or several leaf query clauses).

![image](https://github.com/savannahc502/SavC-TechJournal-SEC300/assets/113316987/a0ef67a3-d31f-4bef-bac4-cd7cdc84e3f5)

***

## Step 4: Elasticsearch Query Challenges

Part 1: Elasticsearch URI Searches
* Go to your Kibana page (http://your_public_ip:5601) and review the log entries for the apache logs ingested via logstash (Analytics-Discover)
  - _Make sure to change the time period in the top right corner!_
* Identify some of the parameters (fields) in the log entry (such as "message", "referrer", "verb", "clientip", "request"
* Use curl with the _search api call to query for specific parameter/value entries in the Apache log.
  - Run the command in the CLI, NOT Kibana
* Remember - syntax will be like "curl -XGET 'ip_of_server:9200/_search?q=parameter:value&pretty' 
* Submit Screenshots of at least two different successful  URI queries of apache log data

Part 2: Elasticsearch Query DSL
* Do some research on example Query DSL queries
* The Query DSL on this page is a good starting point https://www.elastic.co/guide/en/elasticsearch/reference/current/search-your-data.html
* Review the data that is returned from your queries against the Apache logs
* Demonstrate 2 examples of using a Query DSL to retrieve data from the Apache logs
* can use curl or Kibana Console (from Kibana: Management - DevTools)
* Submit Screenshots of at least two different successful Query DSL queries
