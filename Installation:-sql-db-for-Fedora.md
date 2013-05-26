We recommend using mysql, so that's what the instructions reflect.

1. Install mysql-server	`sudo apt-get install mysql-server` (Ubuntu) `sudo yum install mysql mysql-server mysql-devel` (CentOS)
1. Note the version of mysql-server you installed - it's listed in the download/install output
1. Secure mysql-server and set a root password. On Ubuntu, the installer will prompt you to set a root password. On CentOS, you must start mysql with `sudo service mysqld start`, then run `/usr/bin/mysql_secure_installation` and follow [the prompts to set the password and secure the db.](https://github.com/curationexperts/bawstun/wiki/Installation:-sql-db-for-Fedora:-securing-mysql-on-CentOS).
1. If using CentOS, set mysql to run automatically on startup/reboot `sudo chkconfig mysqld on`
1. Move mysql, configure data directory	 
`sudo service mysqld stop`  
`sudo cp -a /var/lib/mysql/ /opt/`  
`sudo mkdir /etc/mysql`  
`sudo mv /etc/my.cnf /etc/mysql/`  
1. Edit the my.cnf file and change the data directory  line to read:
datadir=/opt/mysql
1. If using SELinux on CentOS, update SELinux for the new mysql location. See more details [here](http://crashmag.net/change-the-default-mysql-data-directory-with-selinux-enabled).  
`sudo yum install policycoreutils-python`  
`sudo semanage fcontext -a -t mysqld_db_t "/opt/mysql(/.*)?"`  
`sudo restorecon -Rv /opt/mysql`  
You may need to stop/start SELinux with `sudo setenforce 0`, then restart it with `sudo setenforce 1`.  
1. Configure mysql for fedora  
     1. set storage to InnoDB  
     `sudo mkdir /etc/mysql/conf.d`  
```cat << EOF | sudo tee /etc/mysql/conf.d/innodb_engine.cnf
[mysqld]
default-storage-engine = InnoDB
EOF```  
     1. Set character set to utf8  
These variables are for mysql v 5.4 or lower – for >=5.5, use `[mysqld] character-set-server`, for >= 5.6 use `[client] character_set_client`  
```cat << EOF | sudo tee /etc/mysql/conf.d/utf8_charset.cnf
[mysqld]   
default-character-set=utf8   
[client]   
default-character-set=utf8   
EOF```  
1. Restart mysql `sudo service mysqld start`  
1. Create the mysql databases for fedora. Log in to mysql: `mysql -u root -p`  
Enter mysql root pw, which you set when you configured mysql-server.
These instructions are shown with the mysql prompt and the expected output. To copy the commands into your shell, copy everything AFTER the > up to the semicolon; the expected output is the section after the semicolon.  
`mysql> CREATE DATABASE hydradam_test;  
Query OK, 1 row affected (0.00 sec)`  
`mysql> GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, INDEX, ALTER, CREATE TEMPORARY TABLES, LOCK TABLES ON hydradam_test.* TO 'yourhduser'@'localhost' IDENTIFIED BY 'yourhdpw';`  
`Query OK, 0 rows affected (0.00 sec)`  
`mysql> CREATE DATABASE fedora3;  
Query OK, 1 row affected (0.00 sec)`
`mysql> GRANT ALL ON fedora3.* TO fedoraAdmin@localhost IDENTIFIED BY 'yourfedorapw';  
Query OK, 0 rows affected (0.00 sec)`  
`mysql> GRANT ALL ON fedora3.* TO fedoraAdmin@'%' IDENTIFIED BY 'yourfedorapw';  
Query OK, 0 rows affected (0.00 sec)`  
`mysql> exit`  
`Bye`