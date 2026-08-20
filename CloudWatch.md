

============
Cloud Watch
============

=> It is used for monitoring aws resources.

=> It helps you collect, track, analyze, and respond to data from your AWS infrastructure, applications, and services in real time.

=> CloudWatch Works with EC2, RDS, Lambda, ECS, API Gateway, and many other AWS services


==========
Usecase
==========

=> Create EC2 instance in aws cloud

=> Monitor that EC2 Instance 24/7

=> If EC2 instance CPU utilization is above 50 % then trigger Cloud watch alarm.

=> When alarm got triggered send email notification to management team.


======================================
How to send Email notification in AWS
======================================

=> In AWS we have SNS to send notifications

SNS : Simple Notification Service

=> SNS works based on Pub and Sub Model

	pub : publisher

	sub : subscriber


==============================
Cloud Watch & SNS - Lab Task
==============================	

1) Create SNS Topic with Standard Create option

		Topic Name : ashokit

2) Create Email Subscription in SNS Topic (Confirm Subscription recieved in email)


3) Create EC2 Instance and Configure Cloud Watch Alaram To Monitor That instance.


-> Select EC2 Instance -> Actions -> Monitor and trouble Shoot -> Manage Cloud Watch Alarms -> Create cloud watch Alarm

Alaram Notification : Select SNS Topic which we have created

Alaram Thresh Hold : Avg CPU Utiliation >= 3%


4) Connect to EC2 VM using ssh client and increase load 

  $ sudo yum install stress -y
  $ sudo stress --cpu 8 -v --timeout 180s

Note: Execute stress command 3 to 4 times...  

5) Observe the behaviour of Cloud Watch / Alaram / SNS  
    (We should get Email Notification)

Note: When Alarm got triggered, its status will be changed to 'In Alarm'


================================================================================

Note-1 : AWS Cloud Watch 10 metrics are free, if we cross that then bill will be generated.

Note-2 : AWS SNS topic 1000 email notifications are free, if we use more than that then bill will be gernated.