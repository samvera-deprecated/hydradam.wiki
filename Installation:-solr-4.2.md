# Notes
Solr indexes the content and metadata of your HydraDAM for quick and easy searching.

# Steps
We recommend installing all the components of the project in /opt. These example instructions are all copy/paste.  If you want to name your project something other than 'hydradam' you'll need to make appropriate changes in steps #4 and #12. These instructions have been tested with solr 4.2 and may or may not work with later versions.

1. Change directory to the install directory  `mkdir -p /opt/install && cd /opt/install`  
1. Download solr 4.2  `wget http://www.globalish.com/am/lucene/solr/4.2.0/solr-4.2.0.tgz` or `wget http://archive.apache.org/dist/lucene/solr/4.2.0/solr-4.2.0.tgz`
1. Unpack the tarball  `tar xvzf solr-4.2.0.tgz`
1. Double-check that your $HYDRA_NAME variable is set  `echo $HYDRA_NAME` should return "hydradam"  
1. Create the solr project directories	`mkdir /opt/solr /opt/solr/$HYDRA_NAME /opt/solr/$HYDRA_NAME/lib`
1. Put the solr .war file in the main project directory  `cp ./solr-4.2.0/dist/solr-4.2.0.war /opt/solr/$HYDRA_NAME`
1. Copy necessary java archives to lib  `sudo cp ./solr-4.2.0/dist/*.jar /opt/solr/$HYDRA_NAME/lib`
1. Copy contrib subdirectory  `sudo cp -r ./solr-4.2.0/contrib /opt/solr/$HYDRA_NAME/lib`
1. Double-check the lib directory structure. It should be similar to [projecthydra](https://github.com/projecthydra/hydra-jetty/tree/b1e44bebb69711b384cf3788c38a23c88a00fa5c/solr/lib) - your directory may contain more files depending on the specific solr installation file you used.
1. Copy sample collection1 dir to production  `sudo cp -r ./solr-4.2.0/example/solr/collection1 /opt/solr/$HYDRA_NAME/collection1`
1. Copy the English stopwords up a level  `sudo cp /opt/solr/$HYDRA_NAME/collection1/conf/lang/stopwords_en.txt /opt/solr/$HYDRA_NAME/collection1/conf/`
1. Create the project xml file at `/opt/solr/$HYDRA_NAME/$HYDRA_NAME.xml` with the contents shown below 
```
<?xml version="1.0" encoding="utf-8"?>  
<Context docBase="/opt/solr/hydradam/solr-4.2.0.war" debug="0" crossContext="true">  
    <Environment name="solr/home" type="java.lang.String" value="/opt/solr/hydradam" override="true"/>  
</Context>
```
1. Give the tomcat user ownership of /opt/solr  
Ubuntu: `sudo chown -R tomcat7:tomcat7 /opt/solr`  
CentOS: `sudo chown -R tomcat:tomcat /opt/solr`  
1. Link tomcat to the project xml file  
Ubuntu: `sudo ln -s /opt/solr/$HYDRA_NAME/$HYDRA_NAME.xml /etc/tomcat/Catalina/localhost/$HYDRA_NAME.xml`  
CentOS: `sudo ln -s /opt/solr/$HYDRA_NAME/$HYDRA_NAME.xml /etc/tomcat6/Catalina/localhost/$HYDRA_NAME.xml`  
1. Restart tomcat  
Ubuntu: `sudo service tomcat7 restart`  
CentOS: `sudo service tomcat6 restart`  

# Validation/Verification Steps
1. Check the solr admin page `curl localhost:8080/$HYDRA_NAME/` - you should see html of the solr home page.

# Next Step
Proceed to [Install Redis](https://github.com/curationexperts/hydradam/wiki/Installation%3A-Redis) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation:-Overview) page.