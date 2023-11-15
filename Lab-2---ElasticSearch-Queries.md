PreLab:
* Launch the AWS Academy Learner Lab https://awsacademy.instructure.com/login/canvas
* SSH to your server: ssh -i your-key-pair.pem ubuntu@your-instance-public-ip
  - Replace "your-key-pair.pem" with the path to your private key file, and "your-instance-public-ip" with the public IP address or public DNS name of your EC2 instance.
* The Public IPv4 address will change every new session
* When next login your system make sure to start everything again > Start in this order: Elasticsearch, Logstash, Kibana > `sudo service insertservicename start`
  - `sudo service insertservicename status` to check if it is running


 