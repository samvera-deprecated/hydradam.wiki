# Notes
Java is the language of fedora

# Steps
Java 7 may be preinstalled - if so, `which java` returns "/usr/bin/java" and `java -version` returns "java version 1.7.x"

If no java is installed, use your package manager to install it:  
Ubuntu: `sudo apt-get install openjdk-7-jdk`  
CentOS: `sudo yum install java-1.7.0-openjdk-devel`

If the wrong version of java is installed, install java 7 as above, then configure your machine to use it:
`sudo update-alternatives --config java` to see all available java versions, then select java 7.

# Validation/Verification Steps

# Next Step
Proceed to [Install Tomcat](https://github.com/curationexperts/hydradam/wiki/Installation%3A-Tomcat) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation%3A-Overview) page.