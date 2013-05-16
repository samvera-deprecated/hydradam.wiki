Install tomcat servlet container:  
Ubuntu: `sudo apt-get install tomcat7`  
CentOS: `sudo yum install tomcat6 tomcat6-webapps tomcat6-admin-webapps`

Add the user you're using to do the installation to the tomcat group with `sudo usermod -G tomcat7 -a yourusername` (Ubuntu) or `sudo usermod -G tomcat -a yourusername` (CentOS).

On CentOS, you'll need to set tomcat to start automatically on start/reboot with `sudo chkconfig tomcat6 on`.

If using rvm, add the tomcat user to the rvm group with `sudo usermod -G rvm -a tomcat7` (Ubuntu) or `sudo usermod -G rvm -a tomcat` (CentOS).

