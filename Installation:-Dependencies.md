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

* Development Tools (use sudo yum groupinstall) (installs zlib-devel, apr-devel, apr-util-devel, & git, among other packages)
`sudo yum groupinstall "Development Tools"`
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
```shell
sudo yum install screen wget curl-devel httpd-devel openssl-devel readline-devel ruby-devel \
sqlite-devel mysql-devel tcl ImageMagick-devel nasm libxml2-devel libxslt-devel libyaml-devel
```

# Verification/Validation Steps

# Next Step
Proceed to [Disable SELinux](https://github.com/curationexperts/hydradam/wiki/Installation%3A-Disable-SELinux) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation%3A-Overview) page.