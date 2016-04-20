## Unix/Linux, OS, Other tips:
* Supervisord is a good process control tool. http://supervisord.org/introduction.html
* For package manager look at Conda (http://conda.pydata.org/docs/intro.html), Pip (other than Pip)
* For virtual environment - virtulenv, Conda Virtual Machine - VirtualBox or Vagrant
* /etc/init.d/ is where you put your startup/stop scripts. With RedHat installations you get “service” to start/stop them.
* Now - 'Supervisor' takes away the need of putting scripts in /etc/init.d and just lets you define some properties in supervisor/conf.d/ and it’ll start/stop/manage applications for you. 
  * Note: You’ll need to put supervisor start/stop script in etc/init.d/
* ChkConfig - lets you startup applications on system boot.
* bashrc. or bash .profile is to setup environment/shell on startup.(http://www.joshstaiger.org/archives/2005/07/bash_profile_vs.html)

## Understanding /etc/init.d
http://www.linux-tutorial.info/modules.php?name=ManPage&sec=7&manpage=init.d

## Note about OSX package managers
* http://www.slant.co/topics/511/~mac-package-managers
* http://rkulla.blogspot.com/2014/03/the-path-to-homebrew.html

# Developer's Mac setupything except 
* Good set - includes all except Java/Eclipse etc https://github.com/nicolashery/mac-dev-setup