HydraDAM can ingest and transcode files uploaded via ftp as well as via http. We don't use ftp a lot, so we're not experts on configuring ftp servers. This is how we got ftp uploads working on our testing server. Be aware that ftp is an insecure protocol and this configuration may not protect your server against mis-use.

1. Install vsftp  
Ubuntu: `sudo apt-get install vsftpd`  
CentOS: `sudo yum install vsftpd`
1. Configure vsftpd - see sample /etc/vsftpd.conf
1. Open ports 20, 21, and the PASV range from your vsftpd.conf file
1. Configure the ftp download path in your application 
1. For each user you want to authorize to upload files via ftp, you will need:
    1. An ftp directory with an upload subdirectory `sudo mkdir /opt/ftp/ftpuser1 && sudo mkdir /opt/ftp/ftpuser1/upload`
    1. A unix username with a default group that includes the apache user `sudo useradd –d /opt/ftp/milo –s /bin/bash –g webgroup ftpuser1`
    1. A unix password for that user `sudo passwd ftpuser1` - enter and repeat the password as prompted
    1. A user on the rails app - use an existing user or create a new user in the rails app:
        1. From the home page of your application, click on the "login" link in the top right corner
        1. On the login page, scroll down and click on "Sign up."
        1. Enter an email address and a password, confirm the password, and click the "Sign up" button.
    1. A setting in the rails app pointing the rails app user to the unix user's ftp directory
        1. Log into the rails app as an admin user
        1. Navigate to your HydraDAM admin page (something like _http://yourwebsite/admin/dashboard_)
        1. Select Users (link in upper left corner)
        1. Find the user you wish to authorize for ftp uploads and click on the edit tool
        1. Set the directory to be the ftp directory you created above
        1. Save the user settings
    1. A user config file in /etc/vsftpd_user_conf/ - you must specify the ftp and shell commands the user may use via ftp - 
1. Restart vsftpd `sudo service vsftpd restart`
1. CentOS: set vsftpd to restart automatically on start/reboot 