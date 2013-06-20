These are the default locations of the logs for the various components of the hydra stack. 

### Tomcat logs ###
The catalina.out log is the main tomcat log - other logs in the same directory can also be useful  
Ubuntu: `/var/log/tomcat7/catalina.out`  
Centos: `/usr/share/tomcat6/logs/catalina.out`  

### MySQL log ###
Ubuntu/Centos: `/var/log/mysqld.log`  
Note: this log is owned by the mysql user - you will need to use sudo to view it

### Solr logging ###
Solr logging is directed to the tomcat log; see above.  
Note: if you're using a different servlet (e.g. jetty), your solr messages will show up in that log.

### Fedora logs ###
Many fedora messages are directed to the tomcat log; see above.  
Note: if you're using a different servlet (e.g. jetty), these fedora messages will show up in that log.  
Fedora also generates a more detailed log in the server/log sub-directory of your fedora directory. If you installed fedora in /opt, you'll find a fedora log at /opt/fedora/server/logs/fedora.log.

### Passenger logging ###
Passenger messages are directed to the apache log; see below.

### Apache ###
Ubuntu: `/var/log/apache2/error.log` or `/var/log/apache2/access.log`  
CentOS: `/var/log/httpd/error.log` or `/var/log/httpd/access.log`

### Rails Application ###
By default the application logs to the log sub-directory of your application directory. The filename of the log depends on your rails environment. The rails environment defaults to production. If you are running in production and your code is in /opt/$PROJECT_NAME, then your log will be /opt/$PROJECT_NAME/log/production.log.

### Other ###

* Resque errors are easiest to see in the resque web interface at _http://yourwebsite/admin/queues_  
* By default redis errors are sent to /dev/null when running as a daemon - if you want to log redis errors to a file, change the logfile line in /etc/redis/6379.conf