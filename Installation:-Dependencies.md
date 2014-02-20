# Notes
These libraries provide the tools you need to download, compile, and configure packages required by HydraDAM.

# Steps
1. Install the following development tools & libraries for the HydraDAM project using your package manager (apt-get or yum). 

Ubuntu:

```shell
sudo apt-get install build-essential git git-core curl openssl libreadline6 libreadline6-dev zlib1g \
zlib1g-dev libssl-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt-dev autoconf libc6-dev \ 
ncurses-dev automake libtool bison subversion pkg-config libmagickwand-dev imagemagick \
libcurl4-openssl-dev apache2-prefork-dev libxvidcore-dev
```

CentOS:

1. To install libyaml and libyaml-devel, which are not available through the Centos standard repos, add the epel repo using  
`su -c 'rpm -Uvh http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm'`  

1. Install the CentOS Development Tools package, which includes zlib-devel, apr-devel, git, etc.):  

  1. At your terminal prompt, enter `sudo yum groupinstall "Development Tools"`
  1. Type `Y` when asked *"Is this ok [y/N]"*.  

     The final output should look similar to this (with the ... indicating system generated code that has been intentionally left out of these instructions):  
           _..._  
           _Transaction Summary_  
           _Install: 108 Package(s)_  
           _Total download size: 104 M_  
           _Installed size: 308 M_  
           _Is this ok [y/N]: Y_  
           _..._  
           _Complete!_  
1. Install the remaining tools and libraries with:
```shell
sudo yum install screen wget curl-devel httpd-devel openssl-devel readline-devel ruby-devel \
sqlite-devel mysql-devel tcl ImageMagick-devel nasm libxml2-devel libxslt-devel libyaml-devel
```  
Note: Type `Y` when asked *"Is this ok [y/N]"*. This will happen twice during the installation.
     
The final output should look similar to this (with the ... indicating system generated code that has been intentionally left out of these instructions):  
          _..._  
          _Transaction Summary_  
          _Install: 77 Package(s)_  
          _Total download size: 38 M_  
          _Installed size: 131 M_  
          _Is this ok [y/N]: Y_  
          _..._  
          _Importing GPG key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6_  
          _Userid : EPEL (6) <epel@fedoraproject.org>_  
          _Package: epel-release-6.8.noarch (installed)_  
          _From   : /etc/pki/rpm-gpg/RPM-GPG-KEY-EPEL-6_  
          _Is this ok [y/N]: Y_  
          _..._  
          _Complete!_  

# Verification Steps
Review the output of your install command (apt-get for Ubunto or yum for Centos) to verify that it has completed successfully with no errors. **Do not move on until this command is error-free.** The steps outlined above are not specific to HydraDAM so if you see an error, try copying and pasting it into Google or another search engine to troubleshoot.

# Next Step
CentOS: Proceed to [[Disable SELinux|Installation:-(CentOS-Only)-Disable-SELinux]]  
Ubuntu: Proceed to [[Ruby 2.0 and Rubygems 2.0|Installation:-Ruby-2.0-&-rubygems]]  
or return to the [[Overview|Production-Installation:-Overview]] page.