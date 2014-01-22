# Notes
Apache and Passenger work together to serve up the hydraDAM web pages. Apache is the generic web server; passenger (https://www.phusionpassenger.com/) manages the multiple processes hydraDAM (a ruby on rails app) generates.

# Steps
1. The apache server should already be installed as part of the apache development package (one of the [[dependencies|Installation:-Dependencies]])
1. On CentOS, you'll need to set apache to start automatically on reboot with `sudo chkconfig httpd on`
1. Install the passenger gem  
Ubuntu: `gem install passenger`  
CentOS: you installed passenger as root when you [cloned the git repo & installed the gems] (https://github.com/curationexperts/bawstun/wiki/Installation:-Clone-the-git-repo-&-install-gems)  
1. Install passenger’s apache module  
`passenger-install-apache2-module`  
NOTE: if you see a "command not found" error, find the passenger gem and include the path in your command `/usr/local/lib/ruby/gems/2.0.0/gems/passenger-4.0.2/bin/passenger-install-apache2-module` - the passenger version and/or other parts of this path may be different on your system
1. Follow the installer prompts - you'll need the final output for the next step
1. When the installer is done, configure passenger
   1. create /etc/httpd/conf.d/passenger.conf with the text that begins “LoadModule”. 
   1. add a line at the end of /etc/httpd/conf.d/passenger.conf configuring the PassengerTempDir - see the [[sample passenger.conf file|Sample-passenger.conf]]
   1. create /etc/httpd/conf.d/projectname.conf with the content that begins `<VirtualHost *:80>`, suitably edited to reflect your server’s FQDN and the public directory of your hydra - /opt/hydradam/public if you’ve followed these directions throughout  
1. Install mod_xsendfile for apache
`cd /opt/install`  
`git clone https://github.com/nmaier/mod_xsendfile.git`  
`cd mod_xsendfile`  
`sudo apxs -cia mod_xsendfile.c`  
1. Configure mod_xsendfile by editing /etc/httpd/conf.d/$HYDRA_NAME.conf and adding these two lines:  
`XSendFile on`  
`XSendFilePath /opt/xsendfile`  
between the DocumentRoot line and the start of the <Directory> section  - see  the [[sample $HYDRA_NAME.conf file|Sample-$HYDRA_NAME.conf]] and/or the [xsendfile docs](https://tn123.org/mod_xsendfile/) for more info
1. Create the PassengerTempDir and XSendFile directories referred to in your passenger config `mkdir /opt/passenger_temp /opt/xsendfile`

# Verification/Validation Steps

# Next Step
Proceed to [Create the Production SQL Database](https://github.com/curationexperts/hydradam/wiki/Installation%3A-Create-the-production-database) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation:-Overview) page.