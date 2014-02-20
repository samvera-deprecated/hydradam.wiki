# Notes
Fedora stores the metadata and preservation information for objects your users will upload to HydraDAM.

# Steps
Note: You must have completed the installation of the SQL database before you can install Fedora.

1. Ensure that the permissions on /opt are set correctly before you try to install Fedora by entering the command `sudo chown $USER:$USER /opt` in the terminal window.  

1. Set the environment variables for Fedora by entering the commands below in the terminal window.
   ```shell  
   grep -q '^FEDORA_HOME=' /etc/environment || echo "FEDORA_HOME=/opt/fedora" | sudo tee -a /etc/environment  
   echo 'PATH=$PATH:$FEDORA_HOME/server/bin:$FEDORA_HOME/client/bin' | sudo tee -a /etc/profile.d/fedora.sh  
   ```
  
1. Log out and log back in to reload environment.  

1. Make sure your path is updated, by entering the command `echo $PATH`.  
   The output should look like this: */usr/local/bin:/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/sbin:/opt/fedora/server/bin:/opt/fedora/client/bin:/home/your_username/bin*.  

1. Create and change the install directory by entering the command `mkdir -p /opt/install && cd /opt/install`.
  
1. Get the Fedora 3.6.2 installer by entering the command `wget http://sourceforge.net/projects/fedora-commons/files/fedora/3.6.2/fcrepo-installer-3.6.2.jar`.  
 
1. Run the Fedora installer by entering the command `java -jar fcrepo-installer-3.6.2.jar`. If you make a mistake, you can exit the installer by typing “CANCEL” at any prompt. 

   The installer prompts you to answer several questions. The answers you should give are shown behind the ==> below. When an answer begins with *(default)*, you can just press Enter to accept that as the response and the installer will prompt you for the next response.
   ```text  
   Installation type
   -----------------
   Enter a value ==> custom  
   ```
   ```text  
   Fedora home directory
   -----------------
   Enter a value [default is /opt/fedora] ==> /opt/fedora  
   ```  
   ```text  
   Fedora administrator password  
   -----------------  
   Enter a value Enter a value ==> fedoraAdmin    
   ```  
   ```text
   Fedora server host  
   -----------------  
   Enter a value [default is localhost] ==> localhost
   ```  
   ```text
   Fedora application server context   
   -----------------  
   Enter a value [default is fedora] ==> fedora  
   ```  
    ```text
   Authentication requirement for API-A   
   -----------------  
   Enter a value [default is false] ==> false  
   ```  
    ```text
   SSL availability     
   -----------------  
   Enter a value [default is false] ==> false   
   ```  
    ```text
   Servlet engine       
   -----------------  
   Enter a value [default is included] ==> existingTomcat  
   ```  
    ```text
   Tomcat home directory  
   -----------------  
   (Ubuntu) Enter a value ==> /var/lib/tomcat7
   (CentOS) Enter a value ==> /usr/share/tomcat6  
   ```  
    ```text
   Tomcat HTTP port  
   -----------------  
   Enter a value [default is 8080] ==> 8080  
   ```  
    ```text
   Tomcat shutdown port    
   -----------------  
   Enter a value [default is 8005] ==> 8005  
   ```  
   ```text
   Database  
   -----------------  
   Enter a value ==> mysql  
   ```  
   ```text
   MySQL JDBC driver    
   -----------------  
   Enter a value [default is included] ==> included  
   ```  
   ```text
   Database username  
   -----------------  
   Enter a value ==> fedoraDBAdmin   
   ```  
   ```text
   Database password  
   -----------------  
   Enter a value ==> fedoraAdmin  
   ```  
   ```text
   JDBC URL    
   -----------------  
   Enter a value [default is jdbc:mysql://localhost/fedora3?useUnicode=true&amp;characterEncoding=UTF-8&amp;autoReconnect=true] ==> 
   jdbc:mysql://localhost/fedora3?useUnicode=true&amp;characterEncoding=UTF-8&amp;autoReconnect=true    
   ```  
   ```text
   JDBC DriverClass  
   -----------------  
   Enter a value [default is com.mysql.jdbc.Driver] ==> com.mysql.jdbc.Driver  
   ```  
   ```text
   Use upstream HTTP authentication (Experimental Feature)  
   -----------------  
   Enter a value [default is false] ==> false  
   ```  
   ```text
   Enable FeSL AuthZ (Experimental Feature)    
   -----------------  
   Enter a value [default is false] ==> false  
   ```  
   ```text
   Policy enforcement enabled      
   -----------------  
   Enter a value [default is false] ==> false  
   ```    
   ```text
   Low Level Storage      
   -----------------  
   Enter a value [default is akubra-fs] ==> akubra-fs  
   ```    
   ```text   
   Enable Resource Index  
   -----------------  
   Enter a value [default is false] ==> false    
   ```  
    ```text   
   Enable Messaging  
   -----------------  
   Enter a value [default is false] ==> false    
   ```  
    ```text   
   Deploy local services and demos
   -----------------  
   Enter a value [default is true] ==> true    
   ```  

1. Give the tomcat user ownership of /opt/fedora, by entering the command  
(Ubuntu) `sudo chown -R tomcat7:tomcat7 /opt/fedora`  
(CentOS)`sudo chown -R tomcat:tomcat /opt/fedora`  

1. Restart tomcat, by entering the command    
(Ubuntu) `sudo service tomcat7 restart`  
(CentOS) `sudo service tomcat6 restart`  
and give fedora a good minute or two to get started before you completing the verification steps below.

# Verification Steps
1. To check fedora navigate to http://localhost:8080/fedora or enter the command `curl localhost:8080/fedora/describe` in the terminal window. You should see the address for the default fedora page (which should look similar to this: http://localhost:8080/fedora) in the output.  

# Next Step
Proceed to [[Install solr 4.2|Installation:-solr-4.2]] or return to the [[Overview|Production-Installation:-Overview]] page.