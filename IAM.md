
=====
IAM
=====

=> Identity and Access management

=> It is used to manage users, groups, policies and roles

=> IAM is a free service

Note: When we signup in aws website then by default it will consider that as root account.

=> Root account is very powerfull account with no restrictions.

=> If we login with Root user credentials, we can access everything in AWS cloud.

Note-1 : We shouldn't use root account for day to day activities.

Note-2 : We shouldn't share root account credentials with anyone.

Note-3: Company will not provide root account credentials for team members.


============
IAM User
============

=> For team members IAM user accounts will be created with limited access.

=> For daily activities in aws cloud we should use IAM user account only.

=> For IAM user we can provide below types of accesse permission

		1) Console Access (web login)

				 - uname and pwd

		2) Programmatic Access

				 - AccessKey & SecretKey

Note: Depends on requirement we can provide only one type of acess or we can provide both also.			

===============================
What is an IAM Policy in AWS?
===============================

=> IAM Policy is a document that defines permissions for AWS users, groups, or roles

=> It tells who can do what on which resources, and under what conditions.

=> IAM policies are written in JSON format like below

{
  "Effect": "Allow",
  "Action": "s3:GetObject",
  "Resource": "arn:aws:s3:::my-bucket/*"
}



=================
IAM User Group
=================

=> When we want to provide some permissions for multiple users then we can create IAM user group and we can  add users to that group and we can attach policies to group.


1) Create User Group 

2) Attach Policies to group

3) Add Users to group

Note: The policies attached to group, by default those policies applicable for all the users belongs to that group.


=========
IAM Role
=========

=> IAM role nothing but set of permissions.

Ex-1: EC2 VM wants to create EKS cluster, Then EC2 VM should have IAM Role with EKS permissions.

