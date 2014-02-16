[Insert description of step/item here]

## Steps
1. To stop/start/restart solr, stop/start/restart tomcat (sudo service tomcat7/tomcat6 restart)
1. To stop/start/restart fedora, stop/start/restart tomcat (sudo service tomcat7/tomcat6 restart)
1. To stop/start/restart the web application, you have two options:
     1. restart just passenger: `touch /opt/$HYDRA_NAME/tmp/restart.txt`
     1. restart apache (sudo service apache2/httpd restart)  