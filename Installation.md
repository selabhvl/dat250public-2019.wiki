# Software Development environment

This page explains how to install and validate the software development environment required for the JAVA EE part of the course.

## Version Control: Git

We will use Git for distribution and sharing of code and Projects. We will therefore have:

- create a Github account https://github.com/

- Install Git: We can easily install Git by following the next steps:
   
### Ubuntu 
 The easiest way of getting `git` installed and ready to use is by using Ubuntu's default repositories. 
 It is recommended to have the distribution up to date. Run the next command in the console:
 
`$  sudo apt-get update`

 Then we can download and install the program:
 
`$ sudo apt-get install git ` 

 This will download and install `git` to our system.

### Windows

The most official build is available for download on the Git website. Go to https://git-scm.com/download/win to get our Windows version.
Follow the steps to get the installation completed. Once we finish, we might restart just in case. 
The installation includes a command line version of Git as well as the GUI.

### Mac

There are several ways to install Git on a Mac. The easiest is probably to install the Xcode Command Line Tools. On Mavericks (10.9) or above we can do this simply by trying to run git from the Terminal the very first time.

`$ git --version`

If you don’t have it installed already, it will prompt you to install it.


### First steps

Now that we have Git on our system, we’ll want to do a few things to customize the Git environment. We should have to do these things only once on any given computer; they’ll stick around between upgrades. You can also change them at any time by running through the commands again.

 Still we need to follow some steps to have `git` properly configured.
The easiest way of doing this is through the `git config` command. Specifically, we need to provide our name and email address (the ones we used to create the account) because `git` embeds this information into each commit we do. We can go ahead and add this information by typing:

`$  git config --global user.name "Your Name"`

`$  git config --global user.email "youremail@domain.com"`

We should now have git installed and ready to use on our system. We could see maybe some warnings when committing related to username and email. It is no necessary to do anything, but for more information check [info](https://www.digitalocean.com/community/tutorials/how-to-install-git-on-ubuntu-14-04#how-to-set-up-git).

If we want to check our configuration settings, we can use the git config --list command to list all the settings Git can find at that point:

`$  git config --list`

We can also check what Git thinks a specific key’s value is by typing git config <key>:

 `$ git config user.name`


## Build system: Maven

 Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information. 


**Apache Maven requires Java to be installed. By default, Java is not available in Ubuntu's repository**. 

### Java and Maven in Ubuntu

Add the Oracle Java PPA to Apt with the following command:

`$  sudo add-apt-repository ppa:webupd8team/java`

Next, update your Apt package database with the following command:

`$  sudo apt-get update -y`

Install the latest stable version of Oracle Java 8.

`$  sudo apt-get install oracle-java8-installer`

Verify the Java version by running the following command:

`$  java -version`

We will get something like this:

`java version "1.8.0_161"`

`Java(TM) SE Runtime Environment (build 1.8.0_91-b14)`

`Java HotSpot(TM) 64-Bit Server VM (build 25.91-b14, mixed mode)`

The last thing is to register the `JAVA_HOME` environment variable is set and points to our JDK installation:
 
  1. Check the register path of the JDK: 
  
     `$  sudo update-alternatives --config java`

  2. Copy the path and then open `/etc/environment` using `nano` or other text editor.

     `$  sudo nano /etc/environment

  3. At the end of this file, add the next line (**be sure to replace the path we copied before**).
   
     `JAVA_HOME="/usr/lib/jvm/java-8-oracle"`

  4. Save the file, close it and reload it.

     `$  source /etc/environment`

  5. Check that the environment variable has been correctly established:

     `$  echo $JAVA_HOME`





Now Java in installed, so we can proceed with the Maven installation.
Visit the page https://maven.apache.org/download.cgi and download the "apache-maven-3.5.2-bin.tar.gz" file



### Windows


## Integrated Development Environment: Eclipse

## Java EE Application Server: Glassfish


