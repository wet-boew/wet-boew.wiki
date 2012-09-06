**[Using Git for WET](https://github.com/wet-boew/wet-boew/wiki/Using-Git-for-WET)**

 * [Contributing in Git](#contributegit)

 * [Software Requirements](#softgit)

 * [Getting Started](#gitstart)

 * [Fork WET](#forkwet)

 * [Configure Remotes](#configremote)

 * [Commit](#commit)

 * [Contribute to Original Repository](#contorig)



# <a name="contributegit"/> Contributing in Git

In order to contribute to the WET project, you will have to use Git to commit your changes.  The following is a explanation on using Git for this purpose.  The image below is an illustration of the process you will take when contributing to wet-boew.

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/git_explain.JPG|right|frame|alt=Commiting your work to the wet-boew repository.]]

# <a name="softgit"/> Software Requirements

**GIT HUB** - An account with GitHub is required.  Also, in order to contribute to the project, you will need to download a Git client.  There are a variety of different options, however, Git Bash is used in this tutorial.

Download: http://git-scm.com/downloads.

# <a name="gitstart"/> Getting Started

Create a user name and password at www.github.com.

 * Open GIT Bash 
 * Set your username and email address: 

`$ git config --global user.name "John Doe"`

`$ git config --global user.email johndoe@example.com`

# <a name="forkwet"/> Fork WET

Forking is copying an existing repository to another repository under your user name.  If you do not have read + write privileges, this is the first step to contributing to WET.

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/git-readonly.JPG|right|frame|alt=You only have privileges to read from the wet-boew repository, not write to it.]]

 * Fork an existing repository by going to the repository page on GitHub. In this case, you will want to navigate to: https://github.com/wet-boew/wet-boew.
 * Click on the "Fork" button on the top right. 
  * This will create a copy of the repository on the Git website. This repository is under your user name and does not modify the original wet-boew repository if changes are made to it.
  * Notice how the repository you forked was called wet-boew/wet-boew? Your repository is called "yourusername"/wet-boew. The following image shows an example.

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/git-forkrepo.JPG|right|frame|alt=Your repository will mention where it is forked from.]]

 * Clone the project on your local machine to work on the project.  This will copy all the files folders to your local machine.

`$ git clone https://github.com/"yourusername"/wet-boew.git`

**Important:** Whenever you want to make changes to a repository located on your computer (in this case your wet-boew clone), navigate to it using:

`$ cd "repository name"`

# <a name="configremote"/> Configure Remotes

A remote is a repository stored on another computer, in this case on GitHub’s server. 

When you clone a project, a default remote called "origin" is automatically created which points to YOUR fork on GitHub (not the original repository). 

It is important to point back to the original wet-boew repository by adding a new remote. (This remote is usually named "upstream", but you can call it whatever you want.) This will allow you to fetch the changes made to the original repository and add them to your fork.

`$ git remote add upstream git://github.com/wet-boew/wet-boew.git`

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/git-remotes.JPG|right|frame|alt=A remote is a pointer to a repository on GitHub.]]

Get all of the changes to the WET repository and add them to your local machine using fetch and merge.  The pull command does just that; it fetches the files and folders in the original wet-boew repository and attempts to merge it with the copy on your computer.  You may have to fix any merge conflicts if they appear.

`$ git pull upstream`

###Remove a remote

`$ git remote rm upstream`

# <a name="commit"/> Commit

A commit is essentially a snapshot of all the files in your project at a particular point in time. It is done locally, where you have stored your files, **not** on your GitHub repository. This means that you won't see any changes online - until you perform a [push](#pushfork).

First "add" the files you want to capture in your commit.

`$ git add fileorfolder`

**Note:** Use `$ git add .` to add everything. 

Then commit your changes and add a message.

`$ git commit -m " Whatever message you want to add "`

# <a name="pushfork"/> Push to your fork

* You must push your changes from your local machine to your repository on GitHub's servers. Remember that "origin" is the remote that points to your forked repository on GitHub. 

* “Master” is the branch name. You can create multiple branches, but the default is master. More on that later. 

`$ git push -u origin master`

Remember that this push will update your fork of the original repository on GitHub, **NOT** the original repository itself.  

# <a name="contorig"/> Contribute to Original Repository

In order to contribute back to the original repository (in this case wet-boew/wet-boew), you have to request that someone with read-write access to wet-boew/wet-boew take what you have in your fork and add it to their repository.  This means that they will be performing a **PULL** (fetch and merge) of your forked repository.
In order to inform the wet-boew/wet-boew group to add your files from the fork, you can send the original author a pull request.  A pull request is simply a notice asking them to pull from your fork.

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/git-pullrequest.JPG|right|frame|alt=The pull request process.]]

 * Navigate to your fork of the original repository on GitHub ("your user name"/wet-boew)
 * Make sure that it is updated with all the content you'd like to add to the original repository. 
 * Click on the **Pull Request** button on the top right of the page and send your request. 

[[https://github.com/MaddyDaigle/Wiki_Images/raw/master/git-pullrequestbutton.JPG|right|frame|alt=Select "pull request" when in your repository fork page.]]

If your request is accepted, your changes will be merged with the WET repository on GitHub.


==Related Pages==

*[[Getting Started with WET | https://github.com/wet-boew/wet-boew/wiki/Getting-Started-with-WET]]<br/>
*[[Implementing WET | https://github.com/wet-boew/wet-boew/wiki/Implementing-WET]]<br/>
*[[Developing for WET | https://github.com/wet-boew/wet-boew/wiki/Developing-for-WET]]<br/>