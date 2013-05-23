Install the following development tools & libraries for the Bawstun project using your package manager (apt-get or yum). As of May 2013 the yaml libraries are not available via yum on CentOS; we've included alternate instructions below.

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

CentOS:
* Development Tools (use sudo yum groupinstall)
* git
* screen
* wget
* curl-devel
* httpd-devel
* openssl
* openssl-devel
* readline-devel
* zlib-devel
* ruby-devel
* sqlite-devel
* mysql-devel
* tcl
* ImageMagick
* ImageMagick-devel
* apr-devel
* apr-util-devel
* nasm
* libxml2-devel
* libxslt
* libxslt-devel
* libyaml and libyaml-devel -- NOT available via yum as of 5/2013. Install with:  
`wget http://www6.atomicorp.com/channels/atomic/centos/6/x86_64/RPMS/libyaml-0.1.3-2.el6.art.x86_64.rpm`  
`wget http://www6.atomicorp.com/channels/atomic/centos/6/x86_64/RPMS/libyaml-devel-0.1.3-2.el6.art.x86_64.rpm`  
`sudo rpm -Uvh libyaml-0.1.3-2.el6.art.x86_64.rpm`  
`sudo rpm -Uvh libyaml-devel-0.1.3-2.el6.art.x86_64.rpm`
