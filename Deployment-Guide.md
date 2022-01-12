Deployment Guide:

1) Obtain Hardware

Raspberry Pi or AWS is suitable
We are choosing Raspberry Pi Canakit 4.
Set up the hardware at home



2) Git Setup

We need to set up our virtual environment
* Download VNC from internet for Raspberry Pi.

In terminal, put in the following commands...

pi@raspberrypi:~ $ sudo apt update; sudo apt upgrade

pi@raspberrypi:~ $ sudo apt install python3-pip nginx

pi@raspberrypi:~ $ sudo pip3 install virtualenv

pi@raspberrypi:~ $ cd ~

For the next couple commands, replace 'flask-idea-homesite' with the name of the repository

pi@raspberrypi:~ $ git clone https://github.com/nighthawkcoders/flask-idea-homesite

pi@raspberrypi:~ $ cd ~/flask-idea-ho



3) Link Flask and Python to our virtual environment, which included installing pip packages

* The rest of the terminal commands from here on out are available on the deployment guide in csp.nighthawkcodingsociety.com

We may also need to install a requirements.txt
Once we set up python virtual environment, make sure that you replace 'main.py' with another name

Test the run of Python in browser (more details on [this page](https://csp.nighthawkcodingsociety.com/y2022/deploy)



4) Gunicorn


Run this in terminal: (homesite) pi@raspberrypi:~/flask-idea-homesite $ homesite/bin/gunicorn --bind 0.0.0.0:5000 main:app
Test the gunicorn in browser, and look on nighthawkcsp to see how to get out of virtualnev and get to home directory



5) Create System Files (Gunicorn + Nginx)
Build the Gunicorn configuration file in terminal (with commands from nighthawkcsp)

Build the Nginx configuration file by putting the commands in terminal (Remember to change server name!)

Validate the Gunicorn and Nginx configuartion files and enable the web application service permanently.




5) Public domain/ Port forwarding
* freenom.com : register your public ip address to a unique domain (must match nginx config. files)
* Forward web app onto Raspberry Pi to go on internet (public IP connects to private IP)


6) Certbot
Certificate for web security


Frequency:


After these steps are all done, you can periodically update your website after edits by pulling from github, updating dependencies, and restarting the service file.
-Have all group members push changes to Github at a certain time (probably around 6 pm on Thursday evening), and deploy



Branching procedure

a. creating a branch: On GitHub.com, navigate to the main page of the repository; Optionally, if you want to create your new branch from a branch other than the default branch for the repository, click  NUMBER branches then choose another branch

b. Click the branch selector menu and type a unique name for your new branch, then select Create branch.

How to merge a branch

a. In GitHub Desktop, use the  Current Branch drop-down, and select the local branch you want to update; click Fetch origin to check for commits on the remote branch

b. To pull any commits from the remote branch, click Pull origin or Pull origin with rebase.

c. Resolve any merge conflicts in your preferred way, using a text editor, the command line, or another tool.



Update Procedure:
1) Access Raspberry Pi through VNC viewer
2) Open terminal
3) Command: git pull

Scrum Team member sequence for pushing code:
1) Mahima
2) Shruti
3)Nayana
4)Yolanda
5)Natalie

Nginx Config:

server {
    listen 80;
    listen [::]:80;
    server_name personalityparlor.cf 104.35.26.41:8000;

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/pi/n224p4-beans/beans.sock;
    }
}

Service Config:

[Unit]
Description=Gunicorn instance to serve homesite web project
After=network.target

[Service]
User=pi
Group=www-data
WorkingDirectory=/home/pi/n224p4-beans
Environment="PATH=/home/pi/n224p4-beans/bin"
ExecStart=/home/pi/n224p4-beans/beans/bin/gunicorn --workers 3 --bind unix:beans.sock -m 007 main:app

[Install]
WantedBy=multi-user.target


Issues with Deployment:

New python modules like SQL Alchemy and CRUD, etc are not transferring to RPi
-Make sure you have those modules installed in Intellij and do pip install