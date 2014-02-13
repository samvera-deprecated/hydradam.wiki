# Notes
Tomcat is the java servlet that runs Fedora and Solr.

# Steps
1. Install the tomcat servlet container with your package manager:  
Ubuntu: `sudo apt-get install tomcat7`  
CentOS: `sudo yum install tomcat6 tomcat6-webapps tomcat6-admin-webapps`
1. Add the username you're using to install things to the tomcat group:  
Ubuntu: `sudo usermod -G tomcat7 -a $USER`  
CentOS: `sudo usermod -G tomcat -a $USER`  
1. On CentOS, you'll need to set tomcat to start automatically on start/reboot with `sudo chkconfig tomcat6 on`.
1. Exit your shell and log back in to make sure the group changes take effect
1. (Re)Start your tomcat server  
Ubuntu: `sudo service tomcat7 restart`  
Centos: `sudo service tomcat6 restart`  

# Verification Steps
1. Test your tomcat installation by browsing to http://localhost:8080 or type `curl localhost:8080`. You should see the default tomcat home page, announcing that "It Works!"
1. Test your group membership to be sure it includes the tomcat or tomcat7 group when you enter the `id` command in the terminal. Do not continue until your group membership is updated!

# Next Step
Proceed to [Install SQL db for Fedora](https://github.com/curationexperts/hydradam/wiki/Installation%3A-sql-db-for-Fedora) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation%3A-Overview) page.

