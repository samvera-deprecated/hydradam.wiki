# Notes
The Java runtime is required to run Tomcat, Fedora, and Solr

# Steps
To check if Java 7 is installed, type `which java` which will return _/usr/bin/java_ and `java -version` will return _java version 1.7.x_.

If Java is not installed, use your package manager to install by typing:  
Ubuntu: `sudo apt-get install openjdk-7-jdk`  
CentOS:  
        1. Copy and Paste:  
           `sudo yum install java-1.7.0-openjdk-devel`  
  
        2. The system will ask _Is this ok [y/N]:_, type `Y`.  

           The final output should look like this (with the ... indicating system generated code that has been intentionally left out of these instructions):  
  
       [user.ip.address] sudo yum install java-1.7.0-openjdk-devel  
       ...  
       Transaction Summary  
       =============================================================================  
       Install: 15 Package(s)  
       Total download size: 38 M  
       Installed size: 134 M  
       Is this ok [y/N]: Y  
       ...  
       Complete!  

If the wrong version of Java is installed, use the instructions above to install Java 7. You will then need to configure your machine to use it.  
1. Copy and Paste:  
   `sudo update-alternatives --config java`. You will see all available version of Java. Select Java 7.  

# Validation/Verification Steps
At a terminal prompt, typing `java -version` should return _java version 1.7.x_.

# Next Step
Proceed to [Install Tomcat](https://github.com/curationexperts/hydradam/wiki/Installation%3A-Tomcat) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation%3A-Overview) page.