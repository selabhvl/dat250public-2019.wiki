## Git - Version Control

We will use Git for distribution and sharing of code and projects. As a first step you should create a github account on  https://github.com/ (in case you do not already have an account)

The following explains how to install a git-client on your machine. Further information on how to use git is available via: https://git-scm.com/doc 

### Windows installation

The official build is available for download via the Git website at https://git-scm.com/download/win 

Follow the steps to get the installation completed. 

The installation includes a command line version of Git as well as the GUI. 

### Mac OS installation

There are several ways to install Git on Mac OS. The easiest is probably to install the Xcode Command Line Tools. On Mavericks (10.9) or above you can do this simply by trying to run git from a terminal

`$ git --version`

If you do not already have git installed, you will be prompted to install it.
   
### Ubuntu installation

The easiest way of getting `git` installed and ready to use is by using Ubuntu's default repositories.  It is recommended to have the most up-to-date version. Run the next command in the console:
 
`$  sudo apt-get update`

You can now download and install the git-client using:
 
`$ sudo apt-get install git ` 

### Testing and configuring the installation

To test the installation execute the following command in a shell/terminal (Git bash on Windows)

`$ git --version`

This should result in output similar to

`git version 2.9.1`

The next step is to configure git such that your name and email address will be embedded whenever you commit code to a git repository. This is done using the `git config` command

`$  git config --global user.name "Your Name"`

`$  git config --global user.email "youremail@domain.com"`

If you want to check our configuration settings, you can use the git config --list command to list all configured git settings

`$  git config --list`

We can also check what Git thinks a specific key’s value is by typing git config <key>

`$ git config user.name`

As a final step clone the dat250public git repository to your machine using 

`$ git clone https://github.com/selabhvl/dat250public.git`