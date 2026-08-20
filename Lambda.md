
=============
AWS Lambdas
=============

-> AWS lambdas are used to achieve serverless computing.

-> Serverless computing means run the application without thinking about servers.

-> AWS will take care of servers required to run our application on the fly.

=> The main advantage of serverless computing is, it works based on 'Pay as you use' model.

=> If your application code is executed then only bill be generated. If nobody accessing your application then no bill.

		##  code executed for only 5 mins : bill will generate only for 5 mins.

Note : AWS lambdas works based on function as a service (FaaS).

=> Lambda scales up and down automatically to handle your workloads, and you don't pay anything when your code isn't running.

==================================
Running Java Code with AWS Lambda
==================================

1) Create Lambda Function with 'java 21' runtime

	- Enable Functional URL
	- Auth Type None (Public Access)

Note: Once lambda function got created we can see URL to access that function.

2) Access Lambda function using its URL.

### Git Repo For JAR download : https://github.com/ashokitschool/Jars

3) Upload jar file in 'Code Source'

4) Configure Handler in Runtime

		Class Name : in.ashokit.LambdaHandler

		Method Name : handleRequest

Handler Syntax : className :: methodName

Ex: in.ashokit.LambdaHandler::handleRequest

5) Access Lambda function using its URL and see the response

======================
AWS Lambdas Advantages
======================

1) No Server Management : Fully managed: No need to provision, scale, or maintain servers.

2) Cost - Efficient : Charged only for compute time used.

3) Auto Scaling : Automatically scales with the number of incoming requests.

4) Quick Deployment : Simplified deployment process

5) Supports Multiple Languages : Node.js, Python, Java, Go, .NET

============================
AWS Lambdas Dis-Advantages
============================

1) Cold Start Latency : Initial requests can experience delays when functions are invoked after inactivity (especially for Java, .NET).

2) Execution Timeout Limit : Maximum execution time is 15 minutes per invocation.

3) Debugging Challenges : Harder to debug and troubleshoot compared to traditional servers.

4) Complexity at Scale : Managing large numbers of functions, versions, and triggers can become complex.