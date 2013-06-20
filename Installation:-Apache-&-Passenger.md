1. The apache server should already be installed as part of the apache development package (one of the [dependencies](https://github.com/curationexperts/bawstun/wiki/Installation:-Dependencies))
1. On CentOS, you'll need to set apache to start automatically on reboot with `sudo chkconfig httpd on`
1. Install the passenger gem  
Ubuntu: `gem install passenger`  
CentOS: you installed passenger as root when you [cloned the git repo & installed the gems] (https://github.com/curationexperts/bawstun/wiki/Installation:-Clone-the-git-repo-&-install-gems)  
1. Install passenger’s apache module from the gem `passenger-install-apache2-module` (if you see a "command not found" error, find the passenger gem and include the path in your command `/usr/local/lib/ruby/gems/2.0.0/gems/passenger-4.0.2/bin/passenger-install-apache2-module` - the passenger version and/or other parts of this path may be different on your system), then follow the prompts - you'll need the final output of the installer for the next step
1. When the installer is done, configure passenger
   1. create /etc/httpd/conf.d/passenger.conf with the text that begins “LoadModule”. 
   1. add a line at the end of /etc/httpd/conf.d/passenger.conf configuring the PassengerTempDir. See the [sample passenger.conf file.](https://github.com/curationexperts/bawstun/wiki/Sample-passenger.conf)
   1. create /etc/httpd/conf.d/projectname.conf with the content that begins `<VirtualHost *:80>`, suitably edited to reflect your server’s FQDN and the public directory of your code - /opt/projectname/public if you’ve followed these directions throughout  
1. Install mod_xsendfile for apache
`cd /opt/install`  
`git clone http://github.com/nmaier/mod_xsendfile`  
`cd mod_xsendfile`  
`sudo apxs -cia mod_xsendfile.c`  
1. Configure mod_xsendfile by editing /etc/httpd/conf.d/projectname.conf and adding these two lines:  
`XSendFile on`  
`XSendFilePath /path/to/storage/dir`  
between the DocumentRoot line and the start of the <Directory> section  - see  the [sample projectname.conf file.](https://github.com/curationexperts/bawstun/wiki/Sample-projectname.conf) and/or the [xsendfile docs](https://tn123.org/mod_xsendfile/) for more info
1. Create the PassengerTempDir and XSendFile directories referred to in your passenger config `mkdir /opt/passenger_temp /opt/xsendfile`
1. Make the apache user own the passenger temp and xsendfile directories:  
Ubuntu: `sudo chown www-data:www-data /opt/passenger_temp /opt/xsendfile`  
CentOS: `sudo chown apache:apache /opt/passenger_temp /opt/xsendfile`
