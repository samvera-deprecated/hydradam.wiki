# Notes
The Fedora database stores information about the content in Fedora. The database must be installed before installing the database.

# Steps
These instructions reflect the use of the MySQL database.

1. Install MySQL Server Version 5.6  
Ubuntu:	`sudo apt-get install mysql-server`  
CentOS:
```shell
cd /opt/install  
wget http://repo.mysql.com/mysql-community-release-el6-5.noarch.rpm  
sudo rpm -ivh mysql-community-release-el6-5.noarch.rpm  
sudo yum install mysql-server  
cd /opt
```
1. Confirm that you installed MySQL-server version 5.6 - the version is listed in the download/install output
1. Secure MySQL-server and set a root password.  
Ubuntu: the installer will prompt you to set a root password.  
CentOS: start MySQL with `sudo service mysqld start`, then run `/usr/bin/mysql_secure_installation` and follow [[the prompts to set the password and secure the db|Installation:-sql-db-for-Fedora:-securing-mysql-on-CentOS]]
1. (CentOS only) Set MySQL to run automatically on startup/reboot `sudo chkconfig mysqld on`
1. Move MySQL, configure data directory	 
`sudo service mysqld stop`  
`sudo cp -a /var/lib/mysql/ /opt/`  
`sudo mkdir /etc/mysql`  
`sudo mv /etc/my.cnf /etc/mysql/`  
1. (Ubuntu only) If you are using apparmor, edit /etc/apparmor.d/local/usr.sbin.mysqld to add the lines that allow the /opt/mysql directory:
`/opt/mysql/ r,`   
`/opt/mysql/** rwk,`   
1. Edit /etc/mysql/my.cnf - in the [mysqld] section:
       1. change the data directory line to read:  
       `datadir=/opt/mysql`
       1. set character set to utf8  
       `character_set_server=utf8`  
1. Confirm permissions for MySQL directory and contents: `sudo chown -R mysql:mysql /opt/mysql`
1. Restart MySQL `sudo service mysqld start`  
    CentOS NOTE: if you have trouble restarting MySQL, please confirm that you have [[disabled SELinux|Installation:-Disable-SELinux]]
1. Create the MySQL databases for fedora. Log in to MySQL: `mysql -u root -p`  
Enter the MySQL root password, which you set when you configured MySQL-server.
These instructions are shown with the MySQL prompt and the expected output. To copy the commands into your shell, copy everything AFTER the > up to the semicolon; the expected output is shown in italics.  
mysql> `CREATE DATABASE fedora3;`  
_Query OK, 1 row affected (0.00 sec)_  
mysql> `GRANT ALL ON fedora3.* TO fedoraDBAdmin@localhost IDENTIFIED BY 'fedoraAdmin';`  
_Query OK, 0 rows affected (0.00 sec)_  
mysql> `GRANT ALL ON fedora3.* TO fedoraDBAdmin@'%' IDENTIFIED BY 'fedoraAdmin';`  
_Query OK, 0 rows affected (0.00 sec)_  
mysql> `exit`  
_Bye_

# Validation/Verification Steps
1. Log in to MySQL:  
`mysql -u root -p` 
1. Show the character sets:  
`SHOW VARIABLES LIKE  'char%';`
1. You should see the results below
    ```text
+--------------------------+----------------------------+
| Variable_name            | Value                      |
+--------------------------+----------------------------+
| character_set_client     | utf8                       |
| character_set_connection | utf8                       |
| character_set_database   | utf8                       |
| character_set_filesystem | binary                     |
| character_set_results    | utf8                       |
| character_set_server     | utf8                       |
| character_set_system     | utf8                       |
| character_sets_dir       | /usr/share/mysql/charsets/ |
+--------------------------+----------------------------+
    ```
1. Check the storage engine:  
`SHOW VARIABLES LIKE  'default%';`
1. You should see the results below
    ```text
+----------------------------+--------+
| Variable_name              | Value  |
+----------------------------+--------+
| default_storage_engine     | InnoDB |
| default_tmp_storage_engine | InnoDB |
| default_week_format        | 0      |
+----------------------------+--------+
    ```

# Next Step
Proceed to [Install Fedora](https://github.com/curationexperts/hydradam/wiki/Installation%3A-Fedora) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation:-Overview) page.