We recommend using mysql, so that's what the instructions reflect.

1. Install mysql-server 5.6  
Ubuntu:	`sudo apt-get install mysql-server`  
CentOS:
```shell
cd /opt/install  
wget http://repo.mysql.com/mysql-community-release-el6-5.noarch.rpm  
sudo rpm -ivh mysql-community-release-el6-5.noarch.rpm  
sudo yum install mysql-server  
cd /opt
```

1. Note the version of mysql-server you installed - it's listed in the download/install output
1. Secure mysql-server and set a root password.  
Ubuntu: the installer will prompt you to set a root password.  
CentOS: start mysql with `sudo service mysqld start`, then run `/usr/bin/mysql_secure_installation` and follow [the prompts to set the password and secure the db](https://github.com/curationexperts/bawstun/wiki/Installation:-sql-db-for-Fedora:-securing-mysql-on-CentOS)
1. (CentOS only) Set mysql to run automatically on startup/reboot `sudo chkconfig mysqld on`
1. Move mysql, configure data directory	 
`sudo service mysqld stop`  
`sudo cp -a /var/lib/mysql/ /opt/`  
`sudo mkdir /etc/mysql`  
`sudo mv /etc/my.cnf /etc/mysql/`  
1. (Ubuntu only) If you are using apparmor, edit /etc/apparmor.d/local/usr.sbin.mysqld to add the lines that allow the /opt/mysql directory:
`/opt/mysql/ r,`   
`/opt/mysql/** rwk,`   
1. Edit /etc/mysql/my.cnf and change the data directory line to read:  
`datadir=/opt/mysql`
1. Configure mysql for fedora  
     1. set storage to InnoDB  
     `sudo mkdir /etc/mysql/conf.d`  
     Copy and paste the following block into your terminal window and hit enter

        ```bash
cat << EOF | sudo tee /etc/mysql/conf.d/innodb_engine.cnf
[mysqld]
default-storage-engine = InnoDB
EOF
        ```  
     1. Set character set to utf8  
     **MySQL version 5.1 and lower:** Copy and paste the following block to the end of the `/etc/mysql/my.cnf` file   

        ```text
[mysql]
default-character-set=utf8
        ```  

     **MySQL version 5.2 to 5.4:** Copy and paste the following block into your terminal window and hit enter

        ```bash 
cat << EOF | sudo tee /etc/mysql/conf.d/utf8_charset.cnf
[mysqld]   
default-character-set=utf8   
[client]   
default-character-set=utf8   
EOF
        ```  

     **MySQL version 5.5:** Copy and paste the following block into your terminal window and hit enter

        ```bash 
cat << EOF | sudo tee /etc/mysql/conf.d/utf8_charset.cnf
[mysqld] 
character-set-server=utf8
[client]   
default-character-set=utf8   
EOF
        ```  

     **MySQL version 5.6:** Copy and paste the following block into your terminal window and hit enter

        ```bash 
cat << EOF | sudo tee /etc/mysql/conf.d/utf8_charset.cnf
[mysqld] 
character-set-server=utf8
[client]   
character_set_client=utf8   
EOF
        ```  
1. Confirm permissions for mysql directory and contents: `sudo chown -R mysql:mysql /opt/mysql`
1. Restart mysql `sudo service mysqld start`  
    CentOS NOTE: if you have trouble restarting mysqld, please confirm that you have [disabled SELinux](https://github.com/curationexperts/bawstun/wiki/Installation:-Disable-SELinux)
1. Create the mysql databases for fedora. Log in to mysql: `mysql -u root -p`  
Enter mysql root pw, which you set when you configured mysql-server.
These instructions are shown with the mysql prompt and the expected output. To copy the commands into your shell, copy everything AFTER the > up to the semicolon; the expected output is shown in italics.  
mysql> `CREATE DATABASE hydradam_test;`  
_Query OK, 1 row affected (0.00 sec)_  
mysql>  
```
GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, INDEX, ALTER, CREATE TEMPORARY TABLES, LOCK TABLES ON hydradam_test.* TO hdTests@localhost IDENTIFIED BY 'hdTests';
```  
_Query OK, 0 rows affected (0.00 sec)_  
mysql> `CREATE DATABASE fedora3;`  
_Query OK, 1 row affected (0.00 sec)_  
mysql> `GRANT ALL ON fedora3.* TO fedoraDBAdmin@localhost IDENTIFIED BY 'fedoraAdmin';`  
_Query OK, 0 rows affected (0.00 sec)_  
mysql> `GRANT ALL ON fedora3.* TO fedoraDBAdmin@'%' IDENTIFIED BY 'fedoraAdmin';`  
_Query OK, 0 rows affected (0.00 sec)_  
mysql> `exit`  
_Bye_

### Test your Installation

1. Log in to mysql:  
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