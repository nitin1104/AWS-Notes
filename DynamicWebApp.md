
=======================================
Dynamic Web App - Deployment process
=======================================

=> To develop dynamic web applications we will use below technologies

	Ex: Java, Python, Dot Net, Node JS, PHP etc...

=> We need to perform below tasks to deploy one dynamic web application in aws cloud.

Step-1) Create Network (VPC, Subnets, RT, IGW, NATGW)	

Step-2) Create EC2 Instances

Step-3) Install Required softwares to run application

	Ex: Java, Tomcat...

Step-4) Create Target Group and Load Balancer

Step-5) Setup Auto Scaling Group

Step-6) Deploy our application code	

Note: We are responsible for "infra setup + platform setup + app deployment"


### Note: When we use "AWS Elastic Bean stack" service then first 5 steps will be taken care by Elastic Bean stack. We are responsible for only application deployment.

==================
Elastic Beanstack
==================

=> End to end web application management service.

=> It provides platform as a service (PaaS).

=> AWS will provide ready made platform to run our application when we go for Beanstack.

Note: Upload your code and run your application, aws will take care of infrastructure and platform to run your application.

================================
Elastic Beanstack Pricing Model
================================

=> There is no additional charge for Elastic Beanstalk. 

=> We need to pay for the resources which are created by bean stack.

	Ex: S3 bucket, EC2 Vm, LBR.....

================================
Lab Task on Elastic Beanstack 
================================	

Step-1: Create IAM Role with below 3 policies

		- AWSElasticBeanstalkMulticontainerDocker
		- AWSElasticBeanstalkWebTier
		- AWSElasticBeanstalkWorkerTier

Ex : Role Name : aws_bean_stack_role_1	

Step-2: Create Application using Beanstack

		- Web Server Env
		- Platform : JAVA
		- Sample Application
	
		- EC2 instance profile : Select IAM role we have created above

Note: Once environment is created it will generate DNS to access our application.

============================================
Uploading Java SpringBoot Rest Api Jar file
=============================================

@@ Git Hub Rep For Jar : https://github.com/ashokitschool/Jars

=> Take jar file of java springboot rest app

=> Go to Elastic Beanstack environment and upload your jar file and give version number for your application

	Ex: v1.0

=> Go To enviornment Properties and set SERVER_PORT as 5000

	Ex : SERVER_PORT = 5000	

	- Select Environment
	- Go to Configuration
	- Edit "Updates, monitoring, and logging" option
	- Set Environment Property	and apply	

=> After environment got re-started, we can access our application by using DNS url.	

Note: This DNS url we can map to domain name using Route 53 service.	