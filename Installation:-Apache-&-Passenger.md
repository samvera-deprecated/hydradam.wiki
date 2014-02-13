# Notes
Apache and Passenger work together to serve up the HydraDAM web pages. Apache is the generic web server; passenger (https://www.phusionpassenger.com/) manages the multiple processes HydraDAM (a ruby on rails app) generates.

# Steps
1. The apache server should already be installed as part of the apache development package (one of the [[dependencies|Installation:-Dependencies]])
1. On CentOS, you'll need to set apache to start automatically on reboot with `sudo chkconfig httpd on`
1. Install the passenger gem  
Ubuntu: `gem install passenger`  
CentOS: you installed passenger as root when you [cloned the git repo & installed the gems] (https://github.com/curationexperts/bawstun/wiki/Installation:-Clone-the-git-repo-&-install-gems)  
1. Install passenger’s apache module  
`passenger-install-apache2-module`  
NOTE: if you see a "command not found" error, find the passenger gem and include the path in your command `/usr/local/lib/ruby/gems/2.0.0/gems/passenger-4.0.2/bin/passenger-install-apache2-module` - the passenger version and/or other parts of this path may be different on your system
1. Follow the installer prompts - you'll need two sections of the final output for the next two steps
1. When the installer is done, create the passenger configuration file
   1. Begin the command to create the passenger.conf file  
      `sudo tee -a /etc/httpd/conf.d/passenger.conf <<EOF`
      the computer is waiting for more input and will respond with the prompt `>`
   1. Copy the text that begins "LoadModule" from the passenger output and paste it in at the prompt. 
   1. Add a line to configure the PassengerTempDir
      `PassengerTempDir /opt/passenger_temp`
   1. Add `EOF` on its own line and hit enter to create the file. For reference, see the [[sample passenger.conf file|Sample-passenger.conf]]
1. Create the project configuration file
   1. Begin the command to create the file  
      `sudo tee -a /etc/httpd/conf.d/$PROJECT_NAME.conf <<EOF`
      the computer is waiting for more input and will respond with the prompt `>`
   1. Copy these two lines to begin your configuration file:
   ```
   <VirtualHost *:80>  
   ServerName www.yourhost.com  
   ``` 
   and change `www.yourhost.com` to be your server's name, for example, `www.dcehydradam.com` or `hydradam.publictvstation.org`, then hit enter. You will see the `>` prompt again
   1. Add the rest of the configuration information:
   ```
   # !!! Be sure to point DocumentRoot to 'public'!
   DocumentRoot /opt/hydradam/public
   XSendFile on
   XSendFilePath /opt/xsendfile
    <Directory /opt/hydradam/public >
        # This relaxes Apache security settings.
        AllowOverride all
        # MultiViews must be turned off.
       Options -MultiViews
    </Directory>
   </VirtualHost>
   ```
   and hit enter. You will see the `>` prompt again
   1. Add `EOF` on its own line and hit enter to create the file. For reference, see the [[sample $HYDRA_NAME.conf file|Sample-$HYDRA_NAME.conf]] 
1. Install mod_xsendfile for apache
`cd /opt/install`  
`git clone https://github.com/nmaier/mod_xsendfile.git`  
`cd mod_xsendfile`  
`sudo apxs -cia mod_xsendfile.c`  
for more information, see the [xsendfile docs](https://tn123.org/mod_xsendfile/)
1. Create the PassengerTempDir and XSendFile directories referred to in your passenger config `mkdir /opt/passenger_temp /opt/xsendfile`

# Verification Steps
The complete functionality of this step cannot be tested until you have also completed steps 15, 16, and 17. If you run into issues, please consult the Troubleshooting guide.

# Next Step
Proceed to [Create the Production SQL Database](https://github.com/curationexperts/hydradam/wiki/Installation%3A-Create-the-production-database) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation:-Overview) page.