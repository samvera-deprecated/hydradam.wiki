# Notes
Fedora stores the metadata and preservation information for objects your users will upload to HydraDAM

# Steps
You must have completed the installation of a sql database before you can install fedora.

1. Make sure permissions on /opt are correctly set before you try to install fedora: ``sudo chown $USER:$USER /opt``  
1. Set environment variables for fedora	`grep -q '^FEDORA_HOME=' /etc/environment || echo "FEDORA_HOME=/opt/fedora" | sudo tee -a /etc/environment`  
`echo 'PATH=$PATH:$FEDORA_HOME/server/bin:$FEDORA_HOME/client/bin' | sudo tee -a /etc/profile.d/fedora.sh`  
1. Log out and log back in to reload environment  
1. Make sure your path is updated
`echo $PATH`
The output should include /opt/fedora/server/bin and /opt/fedora/client/bin.
1. Create and change to the install directory `mkdir -p /opt/install && cd /opt/install`  
1. Get the fedora 3.6.2 installer `wget http://sourceforge.net/projects/fedora-commons/files/fedora/3.6.2/fcrepo-installer-3.6.2.jar`  
1. Run the fedora installer. If you make a mistake, you can exit the installer by typing “CANCEL” at any prompt. Start the installer with the command: `java -jar fcrepo-installer-3.6.2.jar`  
The installer prompts you to answer questions. The answers you should give are shown with abbreviated questions below. When an answer begins with (default), you can just press enter to move on. The actual value of your answer is shown after the (default):
`installation type? custom`  
`Fedora home dir? (default) (/opt/fedora)`  
`Admin pw? fedoraAdmin`  
`Server host? (default) (localhost)`  
`Context? (default) (fedora)`  
`API-A? (default) (false)`  
`SSL availability? false`  
`Servlet engine? existingTomcat`  
`Tomcat home dir?`  
(Ubuntu) `/var/lib/tomcat7`  
(CentOS) `/usr/share/tomcat6`  
`Tomcat http port? (default) 8080`  
`Tomcat shutdown port? (default) 8005`  
`Database? Mysql`  
`JDBC driver? (default) (included)`  
`Database username? fedoraDBAdmin`  
`Database password? fedoraAdmin`  
`JDBC URL? (default) (that long string)`  
`JDBC driver class? (default) (com.mysql.jdbc.Driver)`  
`Upstream HTTP auth? (default) (false)`  
`FeSL AuthZ? (default) (false)`  
`Policy enforcement? false`  
`Low Level storage? (default) (akubra-fs)`  
`Enable resource index? (default) (false)`  
`Enable messaging? (default) (false)`  
`Local services? (default) (true)`  
1. Give the tomcat user ownership of /opt/fedora  
(Ubuntu) `sudo chown -R tomcat7:tomcat7 /opt/fedora`  
(CentOS)`sudo chown -R tomcat:tomcat /opt/fedora`
1. Restart tomcat  
(Ubuntu) `sudo service tomcat7 restart`  
(CentOS) `sudo service tomcat6 restart`  
and give fedora a good minute or two to get started before you validate . . . 

# Verification Steps
1. Check fedora. Navigate to http://localhost:8080/fedora or type `curl localhost:8080/fedora/describe` - you should see the html for the default fedora page

# Next Step
Proceed to [Install solr 4.2](https://github.com/curationexperts/hydradam/wiki/Installation%3A-solr-4.2) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation:-Overview) page.