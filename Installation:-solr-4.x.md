We recommend installing all the components of the project in /opt. These example instructions are almost copy/paste - you must replace "projectname" with your actual project's name and "username" with the username you're using to install things. You also need to adapt the tomcat user, tomcat directory, and tomcat service command for your installation in steps 15-17.

1. Move to /opt	`cd /opt`  
1. Give your username ownership of /opt `sudo chown username:username /opt`
1. Download solr 4.x	`wget http://www.globalish.com/am/lucene/solr/4.2.0/solr-4.2.0.tgz`
1. Unpack the tarball	`tar xvzf solr-4.2.0.tgz`
1. Create the solr project directories	```mkdir /opt/solr  
mkdir /opt/solr/projectname```
1. Put the .war file there	`cp /opt/solr-4.2.0/dist/solr-4.2.0.war /opt/solr/projectname`
1. Set up lib directory	`mkdir /opt/solr/projectname/lib`
1. Copy necessary java archives to lib	`cp solr-4.2.0/dist/*.jar /opt/solr/projectname/lib`
1. Copy contrib subdirectory	`cp -r solr-4.2.0/contrib /opt/solr/projectname/lib`
1. Double-check the lib directory structure. It should match [projecthydra](https://github.com/projecthydra/hydra-jetty/tree/master/solr/lib)
1. Copy sample collection1 dir to production 	`cp -r solr-4.2.0/example/solr/collection1 /opt/solr/projectname/collection1`
1. Copy the English stopwords up a level	`cp /opt/solr/projectname/collection1/conf/lang/stopwords_en.txt /opt/solr/projectname/collection1/conf/`
1. Create the project xml file at `/opt/solr/projectname/projectname.xml` with the contents shown below, with no whitespace at top, replacing “projectname” with your project’s name  
```
<?xml version="1.0" encoding="utf-8"?>  
<Context docBase="/opt/solr/projectname/solr-4.2.0.war" debug="0" crossContext="true">  
    <Environment name="solr/home" type="java.lang.String" value="/opt/solr/projectname" override="true"/>  
</Context>
```
1. Give the tomcat user ownership of /opt/solr	`sudo chown -R tomcat:tomcat /opt/solr`
1. Link tomcat to the project xml file	`sudo ln -s /opt/solr/projectname/projectname.xml /etc/tomcat6/Catalina/localhost/projectname.xml`
1. Restart tomcat  
Ubuntu: `sudo service tomcat restart`  
Centos: `sudo service tomcat6 restart`  
1. Check the solr admin page `curl localhost:8080/projectname/` - you should see html of the solr home page.
