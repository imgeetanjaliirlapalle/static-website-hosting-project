# Deploying Static Website on AWS EC2 using nginx Webserver 
## Introduction  
The project is about the photo video which is designed for the creating photo 
and videos There are 6 HTML pages including photo detail, video detail, and 
item listing pages. Creating the html pages photos ,videos , about ,contact 
This website provide the information about the photo and videos. we learned 
how to deploy a static website on Ubuntu using popular web servers such as 
Apache (apache2) and Nginx. 
## Features 
* Ubuntu Server Setup - Deployed on an AWS EC2 instance running Ubuntu. 
* Web Server Flexibility - Configured and Tested with Nginx.  
* Secure Remote Access - Connected to server using SSH and .pem key authentication. 
* File Transfer – Used SCP (Secure Copy) to upload website files from local machine to server. 
* Nginx Configuration – Configured Nginx to serve static files from /usr/share/nginx/html/. 
* Public Accessibility – Website made available globally through the EC2 instance’s public IP. 
## Prerequisites 
Before Deploying the Static Websites you must have:  
1. An AWS account  
2. EC2 Instance (Ubuntu)  
3. Security Groups Configured 
 Port 22 (SSH) 
 Port 80 (http) 
4. SSH key pair  
5. A static Website File ready for Deployment 
# Deployment Steps  
## Step 1 : Download the html css Static Website from browser 

![tg](image/1.png)

 
 
## Step 2:  Extract the folder 
 
![tg](image/2.png)
 
 
## Step3: past  the folder in ssh-key folder in unzip format 
![tg](image/3.png)

## Step4:  Launch EC2 Instance 
1. Give suitable name to the Instance.  
2. Select AMI – amazon_linux. 
3. Select instance type - t3-micro. 
4. Select SSH key pair if have or create a new key pair.  
5. Select Existing Security group allowing SSH traffic (port22) and HTTP traffic (port 80). 
6. Click on Launch Instance.  
## Step5 : Copying Static Website file 
from Local Machine to EC2 Server (ec2-user)  
scp -i <"private-key"> -r <folder_name> ec2-user@public_IP:/home/ec2-user/ 
![tg](image/4.png)

 
 
## Step6: Connect to the EC2 Instance using SSH key 
 ![tg](image/5.png)
 
 
 
1. Go to the SSH key folder and open Git Bash 
2. Copy the SSH command Run connect to the EC2 instance 
## Step7:update and Install the nginx Web Server 
1. Updates and install the nginx in the web server

 Sudo yum update 
 Sudo yum install nginx
![tg](image/6.png)

## Step 8 : Start, enables and check the status of web Server. 
1. Starts the Nginx service immediately.  
2. Enables Nginx to automatically start on every system boot. 
3. Check Status of the Web Serve 
 Sudo Systemctl start nginx  
 Sudo Systemctl enable nginx  
 Sudo Systemctl status nginx 
![tg](image/8.png)


## Step 9 : Copy the Website folder to nginx default directory. 
# navigate to default path  
sudo cp -r website_folder/* /usr/share/nginx/html/  

![tg](image/9.png)

## Step10 : Restarts the nginx service to apply any new changes (like 
updated website files) 
 sudo systemctl restart nginx
![tg](image/10.png)

## Step 11 : Access the Website  
1. Copy the Public IP Address
2. Once the web server is restarted successfully, open any web browser and 
paste your EC2 instance’s public IP address in the address bar
![tg](image/11.png)
