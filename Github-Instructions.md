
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

* Note the distinction between git@github.com: in the first case and git://github.com/ in the second case. I’m not sure why these need to be the way they are, but that’s what works for me.
* Also note the first maria-valero does not need to be the same as the username of maria-valero. You could very well choose:

`git remote add repo_nickname git://github.com/maria-valero/ANSI_project`

* To check this remote add set up:

`git remote -v`

* Make changes to files.
* `git add` and `git commit` those changes
* `git push` them back to github. These will go to your version of the repository.
* Note: if you get an error like:

`error: src refspec master does not match any.`

`error: failed to push some refs to 'git@github.com:maria-valero/ANSI_project'`

Then try `git push origin HEAD:gh-pages` (see [stackoverflow](http://stackoverflow.com/questions/4181861/src-refspec-master-does-not-match-any-when-pushing-commits-in-git).). Typing `git show-ref` can show what reference to put after HEAD.

* Go to your version of the repository on github
* Click the “Pull Request” button at the top.
* Note that your maria-valero’s repository will be on the left and your repository will be on the right.
* Click the green button “Create pull request”. Give a succinct and informative title, in the comment field give a short explanation of the changes and click the green button “Create pull request” again.