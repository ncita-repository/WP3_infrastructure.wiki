# Running XNAT with Vagrant and VirtualBox in MacOS
Brief summary of installation/configuration steps, following the general instructions [here](https://wiki.xnat.org/documentation/getting-started-with-xnat/running-xnat-in-a-vagrant-virtual-machine) to run XNAT in a Vagrant Virtual Machine (VM). 

**Prerequisites:**   
 
You need to have the following packages installed: 
1. **Git** - You can use Homebrew or MacPorts (see for example [here](https://www.atlassian.com/git/tutorials/install-git)) or download the .dmg file from [here](https://git-scm.com/download/mac). Optional: you can also download the desktop application [here](https://desktop.github.com) (see configuration [here](https://github.blog/2013-05-20-installing-git-from-github-for-mac/))
2. **Vagrant** - see [here](https://www.vagrantup.com) to download a .dmg file
3. **VirtualBox** - a .dmg file is available [here](https://www.virtualbox.org) for download. 

**Installation:**

There are essentially two steps needed for the installation. 

First, git clone the xnat-vagrant repository: 
```
git clone --branch master https://bitbucket.org/xnatdev/xnat-vagrant.git
```
this will clone the master branch. If instead you want the develop branch, you can replace _master_ with _develop_ . This will create a xnat-vagrant/ directory, in which you can find tools (gradlew) and directories. Inside xnat-vagrant/configs you find the different configurations you can set up in the next step. 

Second, install/configure: 
``` 
cd xnat-vagrant 
 ./run xnat setup
```
This will run the default configuration for the xnat-release (stable, release version) in the /configs/. You can change it to for example xnat-dev (that will point to the configs/xnat-dev instead) as above or by doing: 
``` 
cd xnat-vagrant/configs/xnat-dev
./setup.sh
```
After this, your VM should be ready. You should see some messages like this: 
``` 
    xnat-release: Your VM's IP address is 10.1.1.17. 
    xnat-release: Your XNAT server will be available at: 
    xnat-release: http://10.1.1.17
```
By default, the VM's IP address will be 10.1.1.17. If the configuration was successful, you can now open this IP address (http://10.1.1.17) in any web browser (tested in Safari and Chrome). To change this IP and other configuration details, such as the administrator email address and SMTP protocol, you can make a copy of the yaml settings file, calling it local.yaml. This is (use your favourite text editor and edit accordingly)  
``` 
cd configs/xnat-dev 
cp config.yaml local.yaml 
emacs local.yaml
``` 
If you get a message like this: 
``` 
    xnat-dev: VM is ready. Please deploy XNAT war and start Tomcat.
    xnat-dev: Afterwards, your XNAT server will be available at: 
    xnat-dev: http://10.1.10.19
```
it probably means you need to start Tomcat internally and deploy XNAT war file (like in the full installation instructions). You can get inside by doing, from your configs/xnat-dev/ directory (check that it contains a file called Vagrantfile) ssh into vagrant:  
``` vagrant ssh ``` 

![](https://github.com/ncita-repository/WP3_infrastructure/blob/master/docs/images/vagrant-ssh.png)

Here you are inside the Ubuntu VM, where you can see the XNAT directories:

<img src="https://github.com/ncita-repository/WP3_infrastructure/blob/master/docs/images/vagrant-xnat.png" width="300" height="200">

and operate the different commands if needed, as described in the full installation instructions. For example, to stop, start or restart Tomcat7 (in case of any failures) you can do:  
``` 
sudo -i 
service tomcat7 status 
service tomcat7 restart
```

If nothing happens when you write the VM's IP address in the browser (if its just blank), check /var/lib/tomcat7/webapps/, as it is probably empty. You can follow steps in the full installation to get a XNAT .war file and deploy it with Tomcat7. To do so (please change the XNAT version according to what you want to use, this is for the latest stable hot fix as of December 2019)
```
cd /var/lib/tomcat7/webapps/
sudo wget https://api.bitbucket.org/2.0/repositories/xnatdev/xnat-web/downloads/xnat-web-1.7.5.6.war 
mv xnat-web-1.7.5.6.war ROOT.war
```

Now you need to stop and start again Tomcat7:
```
service tomcat7 stop
service tomcat7 start
```
With this the VM's IP (e.g. http://10.1.10.19/) should be accesible. 
 
_Tip_ You can check that there is actually a ROOT directory with things now in /var/lib/tomcat7/webapps/. Remember also that you can check the log files in /data/xnat/home/logs (inside ```vagrant ssh```), for any debugging information or in case of errors. 

Another useful tip to manage the VMs is to use directly VirtualBox. With its manager you can see the status of each VM, stop and start them, etc. Looks something like this: 

![](https://github.com/ncita-repository/WP3_infrastructure/blob/master/docs/images/virtualbox.png)