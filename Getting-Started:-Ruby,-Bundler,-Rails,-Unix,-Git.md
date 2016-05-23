# 1. Installation

## 1.1 Ruby

**1.1.1 Check which Ruby version you are currently using:**
```
$ ruby -v
```
Output example:
```
ruby 2.2.4p230 (2015-12-16 revision 53155) [x86_64-darwin15]
```

**1.1.2 If you don't have Ruby installed yet, please go to these installation pages:**

a) Install for Debian/Ubuntu:
* https://www.ruby-lang.org/en/documentation/installation/#apt

b) Install for Mac:
* https://www.ruby-lang.org/en/documentation/installation/#homebrew

c) Install for Windows:
* https://www.ruby-lang.org/en/documentation/installation/#rubyinstaller

**1.1.3 Install via a Ruby Version Manager**

Use a Ruby Version Manager to install multiple Ruby versions. This is handy to switch between different Ruby versions, if different projects require different Ruby versions.
* rbenv
 * https://www.ruby-lang.org/en/documentation/installation/#rbenv
* RVM
 * https://www.ruby-lang.org/en/documentation/installation/#rvm

Please check [here](https://www.ruby-lang.org/en/documentation/installation) for more installation options.

## 1.2 Bundler

**1.2.1 Install the gem packages manager Bundler**
```
$ gem install bundler
```
Note: Any time you don't specify a gem version to install, it will always fetch the latest version.
Learn more about Bundler [here](http://www.bundler.io).

## 1.3 Rails

**1.3.1 Then please install Rails (please be patient, it will take a while):**
```
$ gem install rails
```
**1.3.2 Check which Rails version you are currently using:**
```
$ rails -v
```

## 1.4 Git

Mac:
```
$ brew install git
or:
Download from http://sourceforge.net/projects/git-osx-installer/
```

Linux
```
Ubuntu:
$ sudo apt-get install git

Fedora:
$ yum install git-core
```

Windows:
```
Download from http://msysgit.github.com/
or:
Use the Git package that comes along with the Ruby Installer Bundle mentioned in the Ruby section above
```

## 2. Unix Commands

**2.1 Print the current working directory:**
```
$ pwd
```

**2.2. Change into the directory where you want to create the new project, for example:**
```
$ cd project
```
Hint: Use the `tab` key after `cd` every time you need to check the existing files and folders of a directory.

**2.3. Check what is listed in the current directory:**
```
$ ls
```

# 3. Create a new Rails project

**3.1 Generate your project locally in the current directory with:**
```
$ rails new your_project
```
**3.2 Then change into the new project directory**
```
$ cd your_project
```
**3.3 After your initial Rails app setup, the gem bundler will run automatically to install all default gems for your Rails project. However, every time you have added a new gem, don't forget to run afterwards:**
```
$ bundle install
or:
$ bundle
```
This will install all gems that are listed in the `Gemfile` and lock automatically their gems and version dependencies in the `Gemfile.lock`. *Important: Please only modify the `Gemfile`, not the `Gemfile.lock`!*

**3.4 Start the rails server with:**
```
$ rails server
or:
$ rails s
```
**3.5 Now open your browser and type the default URL:**
```
http://localhost:3000
```
**3.6 Stop the rails server (or most other running programs) with:**
```
$ ctrl + c
```

**3.7 Aside note: If you want to start the rails console, do:**
```
$ rails console
or:
$ rails c
```

# 4. Initialize your Github repository

**4.1 Make sure to be in the right directory and initialize your project as a git project:**
```
$ git init
```
Output example:
```
Initialized empty Git repository in /Users/JaneDoe/Desktop/projects/slam_alphas/.git/
```
**4.2 Add a new remote `origin` (example) along with a URL to your repository:**

a) via SSH:
```
$ git remote add origin git@github.com:rubymonsters/slam-alphas.git
```

b) via HTTPS:
```
$ git remote add origin https://github.com/rubymonsters/slam-alphas.git
```
**4.3 Commit your project to your repository with a short message, for example:**
```
$ git commit -m "Initial commit"
```
**4.4 Push your latest changes to your Github repository with the paramater `upstream`:**
```
$ git push -u origin master 
```

# 5. Get the project by cloning from Github

**5.1 Get a full copy of the project into your local computer:**

a) via SSH
```
$ git clone git@github.com:rubymonsters/slam-alphas.git
```
b) via HTTPS:
```
$ git clone https://github.com/rubymonsters/slam-alphas.git
```

# 6. Frequent Git flow
 
Every time you have changed something in your project, repeat following tasks:**

**6.1 Add files:**

a) Only a single file:
```
$ git add filename
```
b) Add everything in the current directory:
```
$ git add .
```
**6.2 Check the status of your files:**
```
$ git status
```
**6.3 Commit your latest changes with a short message, for example:**
```
$ git commit -m 'Update requirement infos to README file'
```
**6.4 Check the status of your files again:**
```
$ git status
```
**6.5 Push your latest commits to the branch `master` of the remote `origin`:**
```
$ git push origin master
```

# 7. Helpful Git commands

**7.1 Check the branch versions (for example before you push):**

a) locally:
```
$ git branch -v
```
b) all existing branches (local and remote from all contributors):
```
$ git branch -r
```

**7.2 If you are working on a feature, create a separate branch for each feature, for example do:**
```
$ git checkout -b another-branch
```
**7.3 If you want to switch from a current branch to another exisiting branch, for example do:**
```
$ git checkout yet-another-branch
```
You should now have 3 branches:
```
yet-another-branch
another-branch 
master
```
**7.4 If you want to push from the current branch (e.g. yet-another-branch) to the remote branch `origin`, do:**
```
$ git push origin yet-another-branch
```
Note: Your local branch name should have the same name as the branch on Github you want to push to, otherwise it won"t work.

**7.5 If you want to fetch the latest changes from the project, do:**
```
$ git fetch origin master
```
Note: It will fetch the latest changes (merged commits) from the branch `master` of the remote `origin` but will not modify anything in your current local branch.

**7.6 If you want to get the latest changes from the branch `master` of the remote `origin` and want to merge it into your current branch at the same time, do:**
```
$ git pull origin master
```
Hint: Please be careful with `git pull`, it may cause merge conflicts. Better use `git fetch` first, then `git merge` or `git pull`.


 

