# User session constantly expiring
This typically happens when the time of the VM is offset, e.g. when the VM is restarted. The recommended fix is to use chrony, that can be installed and configured as follows:  
```
~$ sudo apt-get install chrony
	~$ sudo systemctl stop chrony.service
	~$ sudo mv /etc/chrony/chrony.conf /etc/chrony/chrony.conf.bak
	~$ sudo wget -O /etc/chrony/chrony.conf https://bitbucket.org/rherrick/xnat-vagrant/raw/09295f0527a26981efec3fb8b570dc37b1f8531f/templates/chrony.conf.tmpl
	~$ sudo systemctl start chrony.service
	~$ sudo timedatectl set-timezone Europe/London
	~$ sudo systemctl stop chrony.service
	~$ sudo chronyd -q
	~$ sudo systemctl start chrony.service
```
If the problem persists despite the instructions above, make sure to clean cookies in your browser. 

# Errors in XNAT log files
**axis.log**
* 2020-02-19 11:26:34,636 [localhost-startStop-1] ERROR org.apache.axis.configuration.EngineConfigurationFactoryServlet - Unable to find config file. Creating new servlet engine config file: /WEB-INF/server-config.wsdd

This seems a not to worry message that happens when starting up Tomcat, as a config file is not provided for the Axis initialisation, as explained by Rick Herrick here:
https://groups.google.com/forum/#!topic/xnat_discussion/FpH1gHTVlNk