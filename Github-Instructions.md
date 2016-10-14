
Here a complete guide for pushing code into our Github repository from Linux machines 

## 1 Installing Git for Linux
Download and install Git for Linux :

`sudo apt-get install git`

## 2 Configuring GitHub
Once the installation has successfully completed, the next thing to do is to set up the configuration details of the GitHub user. To do this use the following two commands by replacing "user_name" with your GitHub username and replacing "email_id" with your email-id you used to create your GitHub account.

`git config --global user.name "user_name"`

`git config --global user.email "email_id"`

The following image shows an example. Use your own username and email (registered on github.com)

![](http://sensorweb.engr.uga.edu/wp-content/uploads/2016/10/user-300x55.jpg)

## 3 Creating a local repository

Create a folder in your system. This will serve as a local repository which will later be pushed onto the GitHub website. Use the following command:

`git init ANSI_project`

If the repository is created successfully, then you will get the following line:

Initialized empty Git repository in /home/maria/ANSI_project/.git/

This line may vary depending on your system.

So here, ANSI_project is the folder that is created and "init" makes the folder a GitHub repository. Change the directory to this newly created folder:

`cd ANSI_project`