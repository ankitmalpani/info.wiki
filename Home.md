Welcome to the info wiki!

[Python](https://github.com/ankitmalpani/info/wiki/python)
* python shell is a helpful resource( REPL ). Just type python on your command line
* pip installer is a great installer for your python libraries (eg: numpy, pandas etc.)
* pip is also a good dependency manager

## Webdev:
* use jsfiddle to test html/css (not javascript)
* a better tool to test javascript is 'Node' REPL
* Most webservices are listed at Programmableweb.com
* PhantomJS is a headless browser - basically helps in testing
* Use Emmet plugin in sublime

## Ruby/Rails:
* Use gem installer
* HttParty is a good rest client library
* Bundler (Bundler.io) is good dependency manager - claims to be good with managing versions
  * gemfile is where you specify dependencies
* Controllers contain actions
  * actions specify logic that will be executed when a route is hit with  an http method (GET, POST etc)
* By convention Controller names are plural while Model names are singular
* Spec + Capybara can be used for some intuitive testing
  * Cabpybara is acceptance testing framework (tries to simulate how a user would interact with the system)
  * Spec is just another way of writing unit tests


## Sublime Text:
* Use Package Control for installing various plugins. http://www.packagecontrol.io


## Unix/Linux, OS, Other tips:
* Supervisord is a good process control tool. http://supervisord.org/introduction.html
* For package manager look at Conda (http://conda.pydata.org/docs/intro.html), Pip (other than Pip)
* For virtual environment - virtulenv, Conda Virtual Machine - VirtualBox or Vagrant
* /etc/init.d/ is where you put your startup/stop scripts. With RedHat installations you get “service” to start/stop them.
* Now - 'Supervisor' takes away the need of putting scripts in /etc/init.d and just lets you define some properties in supervisor/conf.d/ and it’ll start/stop/manage applications for you. 
  * Note: You’ll need to put supervisor start/stop script in etc/init.d/
* ChkConfig - lets you startup applications on system boot.
* bashrc. or bash .profile is to setup environment/shell on startup.(http://www.joshstaiger.org/archives/2005/07/bash_profile_vs.html)


## Favorite Stack Overflow pages
* http://stackoverflow.com/questions/10455947/how-do-homebrew-pip-easy-install-etc-work-so-that-i-can-clean-up

