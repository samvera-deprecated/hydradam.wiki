Once Solr is installed, you can administer your index directly using the Solr Admin page. If you followed the installation instructions here, which use the defaults (tomcat on port 8080, solr context of "$PROJECTNAME"), then the Solr Admin page will be at http://localhost:8080/$PROJECTNAME/ - you must include the trailing slash.  
If you are accessing the machine remotely, you will need to open a secure tunnel to the host machine using:  
ssh –L localport#:localhost:remoteport# remotehostname  
for example  
ssh -L 8480:localhost:8080 remotehostname  
maps your local port 8480 to the remote port 8080 so you can open a browser window to localhost:8480/$PROJECTNAME/ to see the Solr admin page. This page is not password-protected, so you should run a firewall to keep your solr instance secure.
