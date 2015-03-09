# Using Git

Although Github repositories in its nature support basic version control operations via SVN, our preferable, main and one and only **version control system** to use this repository **will be Git**.

Git comes with a set of endless available operations and with a concept very different from Subversion. Despite this fact, for the needs of the project hosted in the current repository we would need **no more than 10 operations** unless something crucial happens.

In order to avoid mistakes by using different clients for git, that makes different bundle of operations in a single click which could result in an inconsistency and conflicts, the **console client for Git** is preferable to be used.

Windows users could download it from https://github.com/msysgit/msysgit/releases/ . It should come with a Git environmental variable and a unix-like terminal called **git bash**.

Linux users could download and install from the default package repository via "**apt-get/aptitude/yum install git**".

Once git is installed, check if it works by writing "git" in the terminal.

**_If everything works, go ahead. Otherwise, try again._**

Big projects sometimes consist of many **big components** that somehow are glued inbetween. Since changes in one of these big components could easily **break the dependant functionalities**, each of these components' workflow should be separated in **different branch**. Branches could be branched till an endless fractal is reached, but hopefully we won't need two or more different nodes of a single feature. However, it will not be a problem, if it's necessary.

The flow below is the preferred one and will walk you through initializing the working copy, reaching commits, merges and pushes. 


**Initializing a repository:**

1. cd path/to/working/copy/root
1. git init .
1. git remote add origin {{repo-url}}

1. * In older versions of git an origin branch is required, so you should add "**master**" after the repo-url
1. * In some versions you'd need to create a local master branch before pull: **git checkout -b master**

1. git pull origin master
1. git pull origin {{branchName}} (if a branch is not merged with master, but you need to work on it) 

**Setting up credentials in order to interact with the repository:**

1. git config user.email yourEmail@example.com
2. git config user.name YourGithubUserName

**Check what changes you have done so far:**

1. git status

**Update to latest version:**

1. git pull

**Add files to commit:**

1. git checkout {{branch-name}}
2. git add path/to/file/filename
3. git add . (adds everything)

**Remove files to commit:**

1. git checkout {{branch-name}}
2. git rm path/to/file/filename
3. git rm . (removes everything?!)

**Commiting files**
 
1. git commit -m "message for commit"

**Merging commits:**

1. git checkout master
2. git merge --no-ff {{branch-name}}

**Pushing commits to master branch:**

1. git push origin master

**Revoking changes of a local file in order to avoid conflicts:**

1. git checkout path/to/file/filename

