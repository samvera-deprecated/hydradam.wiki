1. Install passenger’s apache module from the gem  
`/usr/local/lib/ruby/gems/2.0.0/gems/passenger-4.0.0.rc4/bin/passenger-install-apache2-module`  
and follow the prompts  
1. When the installer is done, create two config files
   1. /etc/httpd/conf.d/passenger.conf with the text that begins “LoadModule”, and
   1. /etc/httpd/conf.d/projectname.conf with the content that begins <VirtualHost *:80>, suitably edited to reflect your server’s FQDN and the public directory of your code (should be /opt/projectname/public if you’ve followed these directions throughout)  
1. If you're using SELinux on CentOS, modify it for passenger:
   1. Temporarily go into SELinux permissive mode: `sudo setenforce 0`
   1. Restart Apache: `/sbin/service httpd restart`
   1. Start using your Rails application
   1. Walk through SELinux log and generate new SELinux policy module `grep httpd /var/log/audit/audit.log | audit2allow -M passenger`
   1. Install newly created SELinux module `semodule -i passenger.pp`
   1. Switch SELinux back into enforcing mode `setenforce 1`
1. Add mod_xsendfile to apache  
`git clone http://github.com/nmaier/mod_xsendfile`  
`cd mod_xsendfile`  
`sudo apxs -cia mod_xsendfile.c`  
`cd ..`
1. Configure mod_xsendfile by editing /etc/httpd/conf.d/projectname.conf and adding these two lines:  
`XSendFile on`  
`XSendFilePath /path/to/storage/dir`  
between the DocumentRoot line and the start of the <Directory> section - see [xsendfile docs](https://tn123.org/mod_xsendfile/) for more info
