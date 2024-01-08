**We now need to create security group for Node servers**: 

![image](https://github.com/yaswanthmedisetti/Sample/assets/155810198/c4df6d46-5ecf-49b7-99eb-63279770c3aa)

![image](https://github.com/yaswanthmedisetti/Sample/assets/155810198/1a264923-2efb-455c-af82-6dad69f2b58f)

* Create  a tag for this security group. All resources for the SmartWinnr Production will be having the name tag = smartwinnr_node_prd_sec_grp 
* CREATE NODE EC2 INSTANCE 

* We will create 1 EC2 instance. Later on we will see how to create more instances from this one using autoscaling etc. 

* EC2 IAM ROLE 

* Since we want to spin other EC2 versions from this using autoscaling etc., we need to use an IAM role while creating the EC2 instance. Go to IAM->Roles. Create a new role EC2NodeUser. (No need to create for new Datacenter like Mumbai, already created). Attach “Mobillions3BackupPolicy” to this role. Now during EC2 instance creation, select this role. 



Instance Type (Step 2) 

General Purpose,** t3.medium** (old m3.medium), 1 vCPUS, 3.75GB Memory, 1X4 SSD Storage,  

Configure Instance Details (Step 3) 

No. of instances: 1 

Purchasing option: Leave Default value 

Network: Default value 

Subnet: ap-south-east-1a (This will be set to ap-south-east-1b for the other instance. See architecture diagram) 

Auto-assign Public IP: Default 

IAM role: EC2NodeUser 

Shutdown behavior: stop 

Enable termination protection: Yes 

Storage (Step 4) 

Root: Volume 

Type: Root 

Device: Default 

Snapshot: Default 

Size: 15 GB 

Volume Type: General Purpose (SSD) 

IOPS: Default 

Delete on Termination: False 

Encrypted: False 

 

App Volume 

Type: EBS 

Device: Default 

Snapshot: None 

Size: 5 GB (old 20 GB) 

Volume Type: General Purpose (SSD) 

IOPS: Default 

Delete on Termination: False 

Encrypted: Yes 

Tag Instance(Step 5) 

Name: node_apsouth1_swinnr_prd ec2_1 (old smartwinnr_prd_node_1) 

Group: smartwinnr_prd 

Owner: MobillionLabs 

Stack: Node 

Environment: Production 


Name the volumes 

Need to put tag in all the storages after EC2 creation. Go to the Volumes and give the following names: 

Root Volume 

smartwinnr_` 

App Volume 

smartwinnr_prd_node_app_volume_1 

Note: Tags with these names will automatically get created.  


* BASIC INSTANCE CONFIGURATION 

* NAME THE SERVER 

* Follow instructions from Mobillion Amazon Deployment Guide – Name the Server section. 

* UPDATE THE OS 

* Follow instructions from Mobillion Amazon Deployment Guide – Update the OS section 

* FORMAT NEWLY ATTACHED VOLUMES 

* Follow instruction from Mongodb Format Newly Attached in this document 

* The volume where all node app folders will reside is /apps . Use that during formatting and mounting of volume. 

* Very important – the fstab for the app block should be like: 

* UUID=9ba9f73a-8c2d-4b39-b779-a5d5a90b2885 /apps xfs defaults,auto,noatime,exec 0 0 

* //Check Mail Not Going section in this document for explaination 

* INSTALL AWS CLI 

* Follow instructions from the Initial Setup section 

* INSTALL FFMPEG 

* Refer to https://sysadminxpert.com/install-ffmpeg-on-centos-7/#Step_4_Verify_the_FFmpeg_version 

 

* cd /opt 

* sudo wget https://johnvansickle.com/ffmpeg/builds/ffmpeg-git-amd64-static.tar.xz 



* Verify FFmpeg tar file using md5sum 

* sudo wget https://johnvansickle.com/ffmpeg/builds/ffmpeg-git-amd64-static.tar.xz.md5 

* md5sum -c ffmpeg-git-amd64-static.tar.xz.md5 

 

//Untar  

sudo tar xvf ffmpeg*.xz 

cd ffmpeg-*-static 

//Simlink 

sudo ln -s "${PWD}/ffmpeg" /usr/local/bin/ 

sudo ln -s "${PWD}/ffprobe" /usr/local/bin/ 

 

//Check ffmpeg 

 
ffmpeg 

 

//Take AMI 

//Chck fi working 

//Add back to ALB 

SEND MAIL ON NODE CORE DUMP 

Add the scripts under scripts/aws/check_coredump.sh in smartwinnr git repo to /apps/nodeapps/scripts and give execution access. 

su nodejs 

mkdir -p /apps/nodeapps/scripts 

cd /apps/nodeapps/scripts 

vi check_coredump.sh 

//Add content from scripts/aws/check_coredump.sh in smartwinnr git repo 

chmod u+x check_coredump.sh 

 

./check_coredump.sh	//For testing 

 

  

 

* * * Create a cron job that checks every 5 mins .and if there is core dump, sends a mail to awsalarm@smartwinnr.com 

sudo su //This is very important it will only work with root user 

crontab -e 

*/5 * * * * /apps/nodeapps/scripts/check_coredump.sh  >> /var/log/node_alert.log 2>&1 

 

INSTALL FLUENTD 

//Refer to http://docs.fluentd.org/v0.12/articles/install-by-rpm  

cd /tmp 

sudo curl -L https://toolbelt.treasuredata.com/sh/install-redhat-td-agent2.sh | sh 

sudo service td-agent start 

sudo chkconfig td-agent on 

//Init script is in /etc/init.d/td-agent 

//Change configuration file 

sudo vi /etc/td-agent/td-agent.conf 

//Check if @type  forward is already present, if yes, just edit. 

 

<source> 

  @type forward 

  port 24224 

</source> 

## all node events are matched here 

<match nodeFluent> 

  @type stdout 

</match> 

//Restart  

sudo /etc/init.d/td-agent restart 

//Check fluentd log 

tail -f /var/log/td-agent/td-agent.log 

Install secure-forward – We need to forward the logs to the fluentd server. So we need this plugin. 

 

sudo /usr/sbin/td-agent-gem install fluent-plugin-secure-forward 

 

//Add the certificate file from the fluentdserver 

sudo mkdir –p /etc/td-agent/certs/fluentd_server_cert 

cd /etc/td-agent/certs/fluentd_server_cert 

sudo vi ca_cert.pem 

//Copy the certificate from the fluentd server – login to the fluentd server and do cat /etc/td-agent/certs/ca_cert.pem 

//Change config file to add certificate file etc. 

sudo vi /etc/td-agent/td-agent.conf 

# Ship data to the aggregator over SSL. ip-172-31-29-148.eu-west-1.compute.internal is the FQDN of the fluentd server, which you can get by running the hostname command in the fluentd server. 

<match *.**> 

  type secure_forward 

  shared_key K0SfpR94Srr78i7duyhFQzs9GR4w0bXs 

  self_hostname ip-172-31-31-120.eu-west-1.compute.internal 

  secure no 

  cert_path /etc/td-agent/certs/fluentd_server_cert/ca_cert.pem 

  enable_strict_verification false 

  <server> 

    host  ip-172-31-29-148.eu-west-1.compute.internal 

    hostlabel ip-172-31-29-148.eu-west-1.compute.internal 

  </server> 

</match> 

//Restart service 

sudo /etc/init.d/td-agent restart 

 

CREATE SWAP FILE 

Follow instructions from Mobillion Amazon Deployment Guide – Create Swap File section. 

Allocate 4 GB Swap space. 

SET THE ENVIRONMENT 

vi /etc/environment 

//For Ireland 

export NODE_ENV=production 

export productionUrl=app.smartwinnr.com 

export MONGOHQ_URL=mongodb://smartwinnr_rw:KQm3cLaRFsFI6meOt0jI@ip-172-31-25-150.eu-west-1.compute.internal:27017,ip-172-31-33-255.eu-west-1.compute.internal:27017,ip-172-31-0-209.eu-west-1.compute.internal:27017/smartwinnr_prd?authSource=admin 

export LOG_DIR=/apps/nodeapps/logs 

export MONGO_REPLICA_NAME=smartwinnrReplicaSet 

export AWS_ACCESS_KEY=AKIAI6WCUWP2CHJ4FE5A 

export AWS_SECRET_KEY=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 

export S3_BUCKET=smartwinnr.app.resource 

export AWS_REGION=eu-west-1 

export S3_MEDIA_BUCKET=swvideoelasticconvertorprod-source-1hzsjpkr9g6y7 

export REDIS_HOST=redis.smartwinnr.com 

export ES_HOST_URLS=172.31.27.100,172.31.43.63,172.31.11.13 

export ES_USERNAME=elastic 

export ES_PASSWORD=<Password from MacPass> 

export REPORT_DOWNLOAD_DIR=/apps/nodeapps/report_download_dir 

export S3_CLOUDFRONT_ENDPOINT=d31ve827xvn2rx.cloudfront.net 

//End of Ireland 

//New for Mumbai 

export NODE_ENV=production 

export productionUrl=ap-south-1.smartwinnr.com 

export MONGOHQ_URL=mongodb://smartwinnr_rw:KQm3cLaRFsFI6meOt0jI@ip-172-31-21-26.ap-south-1.compute.internal:27017,ip-172-31-7-47.ap-south-1.compute.internal:27017,ip-172-31-6-72.ap-south-1.compute.internal:27017/smartwinnr_prd?authSource=admin 

export LOG_DIR=/apps/nodeapps/logs 

export MONGO_REPLICA_NAME=apsouthSmartwinnrReplicaSet 

export AWS_ACCESS_KEY=AKIAI6WCUWP2CHJ4FE5A 

export AWS_SECRET_KEY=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 

export S3_BUCKET=ap-south-1.smartwinnr.app.resource 

export AWS_REGION=ap-south-1 

export S3_MEDIA_BUCKET= apsouth1swvideoelasticconvertorprod-source-5r7anu3zku88 

export REDIS_HOST=apsouth1redis.smartwinnr.com 

export ES_HOST_URLS=72.31.27.112 

export ES_USERNAME=elastic 

export ES_PASSWORD=<Password from MacPass> 

export REPORT_DOWNLOAD_DIR=/apps/nodeapps/report_download_dir 

export S3_CLOUDFRONT_ENDPOINT=d3bbcbtlktwbe4.cloudfront.net 

PM2 Environment Issue: 

Pm2 is not reading from /etc/environment file. So whenever you’re restarting pm2, do this: 

pm2 restart 0 --update-env 

CREATE ADMIN-OWNED FOLDERS 

sudo mkdir –p /apps/data_backup 

sudo mkdir -p /apps/scripts 

sudo chown -R centos:centos /apps 

NGINX WEBSERVER INSTALLATION 

Do steps in NGINX WEBSERVER INSTALLATION section in Mobillion Amazon Deployment Guide. 

 

//We will not use Naxi – don’t follow this below 

We would install Nginx with Naxsi. So we have to complie nginx from source. 

cd /tmp 

sudo su	//change to root 

mkdir nginx_install 

cd nginx_install 

sudo vi nginx_install.sh 

//Copy paste the content from /Users/shiladitya/nodeProjects/scripts/nginx/nginx_install.sh 

chmod u+x nginx_install.sh 

./nginx_install.sh 

exit	//Exit root user 

The script can give a few errors as shown in red below. Ignore them.






















































































































































































































































































































































































































































































































































































































































































































































<html>
<body>
<!--StartFragment-->
smartwinnr_node_prd_sec_grp_ euwest1 |  
-- | --
  | All MongoDB instances
Inbound Ports | HTTP: 80 (node_elb_security_group_euwest1) Custom TCP: 1443 (node_elb_security_group_euwest1)
Outbound Ports | All open

<!--EndFragment-->
</body>
</html>







Mongodb install image

NAME THE SERVER

Once logged in, change the .bash_profile so that the prompt shows who’s logged in.

cd

vi .bash_profile

//Add the following lines (replace mongo_smartwinnr_prd_1 with your name of the server)

#\u -> user, \W is basename, the rest are terminal colors

PS1='[\e[0;35m]\u[\e[0;33m]@[\e[1;34m] mongo_apsouth1_swinnr_prd_ec2_1:[\e[0;33m]\W [\e[0m]$ '

source ./.bash_profile

UPDATE THE OS

Follow instructions from Mobillion Amazon Deployment Guide – Update the OS section

ENVIRONMENT VARIABLES

We need to have some environment variables set for python backup script to run

sudo vi /etc/environment

export MONGO_CLUSTERADMIN_USERNAME="clusteradminuser"

export MONGO_CLUSTERADMIN_PASSWORD="<password_from_keepass>"

export MONGO_BACKUP_USERNAME="mongobackup"

export MONGO_BACKUP_PASSWORD="<password_from_keepass>"

MONGODB FORMAT NEWLY ATTACHED VOLUMES

Step 7

ls -al /dev/disk/by-uuid/ image

//Suppose we get the de9a1ccd-a2dd-44f1-8be8-0123456abcdef for /xvdb. So the next line will be accordingly: