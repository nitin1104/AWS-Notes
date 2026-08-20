
=========
AWS EFS
=========

=> EFS stands for Elastic File System.

-> AWS EFS lets you create scalable file storage to be used on EC2 instances.

-> EFS we can share with multiple EC2 instances at a time.

-> If we have some configuration files of application and we want to access them in mulitple ec2 instances at a time then we can use EFS concept.

=================
When to use EFS
=================

1) Big Data & Analytics  : Shared storage for parallel processing

2) Backup & Archiving : Persistent, accessible storage

3) Container Storage : Shared volumes for container workloads

4) Webserver Files : Share code and assets across instances


=============================
Step-1 : Create EFS in AWS
=============================

=> Login into the AWS console
=> Go to Services and select EFS under storage
=> Click on Create file system

##### File System ID : fs-0e7c5a811a701d023

=> Create 2 EC2 instances (Amazon Linux AMI)

=> Enable security Group inbound rule with "NFS" protocol with 2049 port number.

================================
Step-2 : Mount EFS to EC2 VM-1
=================================

@@ Mounting means connecting EFS storage to your computer so you can use it like a folder/directory.


# Login to EC2 instance and install the NFS client
$ sudo yum install -y amazon-efs-utils

# Let's create a folder where you want to mount the EFS
$ sudo mkdir efsdir

# Mount EFS Filesystem (Make sure you changed FileSystem ID)
$ sudo mount -t efs -o tls fs-0e7c5a811a701d023:/ efsdir

# Change the directory to the mount point that is created above using the command:
$ cd efsdir

# Create a sample text file:
$ sudo touch f1.txt f2.txt

# Run ls command to list the contents of directory.


================================
Step-3 : Mount EFS to EC2 VM-2
=================================

@@ Mounting means connecting EFS storage to your computer so you can use it like a folder/directory.


# Login to EC2 instance and install the NFS client
$ sudo yum install -y amazon-efs-utils

# Let's create a folder where you want to mount the EFS
$ sudo mkdir efsdir

# Mount EFS Filesystem (Make sure you changed FileSystem ID)
$ sudo mount -t efs -o tls fs-0e7c5a811a701d023:/ efsdir

# Change the directory to the mount point that is created above using the command:
$ cd efsdir

# Run ls command to list the contents of directory.

==========================================
What is the storage limit for Amazon EFS?
==========================================

=> No fixed limit â€” itâ€™s virtually unlimited!

=> Thousands of EC2 instances can mount the same EFS at the same time.