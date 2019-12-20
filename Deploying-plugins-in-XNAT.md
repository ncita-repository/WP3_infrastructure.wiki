# **Deploying plugins in XNAT**

These are some notes on deploying plugins in XNAT, following documentation [here](https://wiki.xnat.org/documentation/xnat-administration/deploying-plugins-in-xnat)

First, make sure nobody is using your XNAT right now (see [here](https://wiki.xnat.org/documentation/xnat-administration/administering-users) for administrator notes on how to check active sessions). Then proceed to stop Tomcat7. If you have a full installation, simply
```
sudo service tomcat7 stop
```
or something like:
```
cd  /opt/tomcat7/bin/
sudo ./shutdown.sh
```
Or from your VM (e.g. if you are running XNAT in Vagrant) 
```
vagrant ssh
sudo -i
service tomcat7 stop
```

Now get the plugin you want to deploy and build it. For example, this is the plugin combining the Viewer and ROI plugins in one by James D'Arcy (ICR)
```
cd /data (for example)
git clone https://JamesDarcy@bitbucket.org/icrimaginginformatics/ohif-viewer-xnat-plugin.git
cd ohif-viewer-xnat-plugin
git checkout dev
./gradlew clean fatjar
```

The deployed jar file will be in ```build/libs/``` for example ```build/libs/ohif-viewer-2.2.0-SNAPSHOT.jar```. Copy it to ```xnat/home/plugins``` e.g. 
```
cp build/libs/ohif-viewer-2.2.0-SNAPSHOT.jar /data/xnat/home/plugins/
``` 

Re-start Tomcat7
``` 
(sudo) service tomcat7 start
```
Now your XNAT should be ready with the new plugin. Open your url, e.g. http://10.1.10.17 (Note, it might take some time to load after re-starting Tomcat7).