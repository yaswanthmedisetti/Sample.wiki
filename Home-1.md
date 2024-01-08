# Welcome to the Sample wiki!
Mongodb install
![image](https://github.com/yaswanthmedisetti/Sample/assets/155810198/8fd938e0-4ec3-4e6c-ac44-a1de39b26983)

NAME THE SERVER 

Once logged in, change the .bash_profile so that the prompt shows who’s logged in. 

cd 

vi .bash_profile 

//Add the following lines (replace mongo_smartwinnr_prd_1 with your name of the server) 

#\u -> user, \W is basename, the rest are terminal colors 

PS1='\[\e[0;35m\]\u\[\e[0;33m\]@\[\e[1;34m\] mongo_apsouth1_swinnr_prd_ec2_1:\[\e[0;33m\]\W \[\e[0m\]\$ ' 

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



ls -al /dev/disk/by-uuid/ 
![image](https://github.com/yaswanthmedisetti/Sample/assets/155810198/140c0055-5bf5-490b-bc89-996e5d78abbb)

 

//Suppose we get the de9a1ccd-a2dd-44f1-8be8-0123456abcdef for /xvdb. So the next line will be accordingly:   