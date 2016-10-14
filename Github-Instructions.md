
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

## 3 Contributing with this repository

* Login into http://github.com with your credentials
* Go to the repository: http://github.com/maria-valero/ANSI_project
* Click the “Fork” button at the top right.
* You’ll now have your own copy of that repository in your github account.
* Open a terminal/shell.
* Type

`git clone git@github.com:username/ANSI_project`

where username is YOUR github username. If you have problems to clone the repository (Permission denied PUBLIC KEY), probably you don't have created a public key for github. For solving this problem, you can follow instructions here: https://gist.github.com/adamjohnson/5682757

* You’ll now have a local copy of your version of that repository.
* Change into that project directory (ANSI_project):

`cd ANSI_project`

* Add a connection to the original owner’s repository.

`git remote add maria-valero git://github.com/maria-valero/ANSI_project`
