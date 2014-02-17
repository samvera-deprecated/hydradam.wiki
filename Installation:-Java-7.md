# Notes
The Java 7 runtime environment is required to run Tomcat, Fedora, and Solr.  

# Steps
1. Verify that Java 7 is installed by entering the command `which java` in the terminal window. This should return _/usr/bin/java_. Additionally, entering `java -version` should return _java version 1.7.x_. If Java 7 is installed, proceed to Step 3.  
1. If Java 7 is not installed, use your package manager to install it.    

   Ubuntu:  
   `sudo apt-get install openjdk-7-jdk`  

   CentOS:  

   1. Enter the command `sudo yum install java-1.7.0-openjdk-devel` in the terminal window.  
   1. Type `Y` when asked *"Is this ok [y/N]"*. 

      The final output should look like this (with the ... indicating system generated code that has been intentionally left out of these instructions):  
  
      _[user.ip.address] sudo yum install java-1.7.0-openjdk-devel_  
      _..._  
      _Transaction Summary_  
      _=============================================================================_  
      _Install: 15 Package(s)_  
      _Total download size: 38 M_  
      _Installed size: 134 M_  
      _Is this ok [y/N]: Y_  
      _..._  
      _Complete!_  

1. You now need to configure your machine to use Java 7. Enter the command `sudo update-alternatives --config java` in the terminal window. You will see all available versions of Java. Select Java 7. The final output should look similar to this:  
  
   _There is 1 program that provides 'java'._  

   _Selection    Command_  
   _-----------------------------------------------_  
   _*+ 1           /usr/lib/jvm/jre-1.7.0-openjdk.x86_64/bin/java_  

   _Enter to keep the current selection[+], or type selection number: 1_  

# Verification Steps
Enter the command `java -version` in the terminal window. This should return _java version 1.7.x_.

# Next Step
Proceed to [[Install Tomcat|Installation:-Tomcat]] or return to the [[Overview|Production-Installation:-Overview]] page.