# Notes
These libraries are required to build things from source.

# Steps
Install the following development tools & libraries for the HydraDAM project using your package manager (apt-get or yum). 

Note: As of May 2013 the yaml libraries are not available via yum on CentOS; we've included alternate instructions below.

Ubuntu:
* build-essential 
* git
* git-core
* curl
* openssl
* libreadline6
* libreadline6-dev 
* zlib1g 
* zlib1g-dev 
* libssl-dev 
* libyaml-dev 
* libsqlite3-dev 
* sqlite3 
* libxml2-dev 
* libxslt-dev 
* autoconf 
* libc6-dev 
* ncurses-dev 
* automake 
* libtool 
* bison 
* subversion 
* pkg-config 
* libmagickwand-dev 
* imagemagick 
* libcurl4-openssl-dev 
* apache2-prefork-dev
* libxvidcore-dev

```shell
sudo apt-get install build-essential git git-core curl openssl libreadline6 libreadline6-dev zlib1g \
zlib1g-dev libssl-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt-dev autoconf libc6-dev \ 
ncurses-dev automake libtool bison subversion pkg-config libmagickwand-dev imagemagick \
libcurl4-openssl-dev apache2-prefork-dev libxvidcore-dev
```

CentOS:

Note: libyaml and libyam-devel are not available through the Centos standard repos, add the epel repo using
`su -c 'rpm -Uvh http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm'`

* Install the Development Tools using `sudo yum groupinstall`. This installs zlib-devel, apr-devel, apr-util-devel, & git, among other packages. To this:  

  1. Copy & paste `sudo yum groupinstall "Development Tools"`
  1. Type `Y` when asked *"Is this ok [y/N]"*.  

     The final output should look like this (with the ... indicating system generated code that has been intentionally left out of these instructions):  
        [user.ip.address] rpm -Uvh http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm  
        ...  
        Transaction Summary  
        Install: 108 Package(s)  
        Total download size: 104 M  
        Installed size: 308 M  
        Is this ok [y/N]: Y  
        ...  
        Complete!


* screen
* wget
* curl-devel
* httpd-devel
* openssl-devel
* readline-devel
* ruby-devel
* sqlite-devel
* mysql-devel
* tcl
* ImageMagick-devel
* nasm
* libxml2-devel
* libxslt-devel
* libyaml-devel 

1. Copy & paste
```shell
sudo yum install screen wget curl-devel httpd-devel openssl-devel readline-devel ruby-devel \
sqlite-devel mysql-devel tcl ImageMagick-devel nasm libxml2-devel libxslt-devel libyaml-devel
```  
     
The final output should look like this (with the ... indicating system generated code that has been intentionally left out of these instructions):  
        [user.ip.address] sudo yum install screen wget curl-devel httpd-devel openssl-devel readline-devel ruby-devel \  
        sqlite-devel mysql-devel tcl ImageMagick-devel nasm libxml2-devel libxslt-devel libyaml-devel  
        ...  
        Transaction Summary  
        Install: 77 Package(s)  
        Total download size: 38 M  
        Installed size: 131 M  
        Is this ok [y/N]: Y  
        ...  
        Importing GPG key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6  
        Userid : EPEL (6) <epel@fedoraproject.org>  
        Package: epel-release-6.8.noarch (installed)  
        From   : /etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6  
        Is this ok [y/N]: Y  
        ...  
        Complete!  

# Verification
Your install command (apt-get or yum) should complete successfully with no errors in the output. Do not move on until this command is error-free. These commands and libraries are not specific to hydraDAM - if you do see errors, Google is your friend.

# Next Step
Proceed to [Disable SELinux](https://github.com/curationexperts/hydradam/wiki/Installation%3A-Disable-SELinux) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation%3A-Overview) page.