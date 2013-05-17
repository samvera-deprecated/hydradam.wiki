HydraDAM (aka bawstun) runs on unix. These installation instructions have been tested on Ubuntu and CentOS. They may or may not work on other flavors of unix.  
We recommend installing production instances without rvm, so this documentation doesn't cover rvm directly, but it does include some hints for rvm users.
* Install [dependencies](https://github.com/curationexperts/bawstun/wiki/Installation:-Dependencies) (development tools & libraries)
* Install [ruby 2.0 and rubygems 2.0](https://github.com/curationexperts/bawstun/wiki/Installation:-Ruby-2.0-&-rubygems)
* Install [java 7](https://github.com/curationexperts/bawstun/wiki/Installation:-Java-7)
* Install [Tomcat](https://github.com/curationexperts/bawstun/wiki/Installation:-Tomcat)
  * configure
* Install a [sql db for Fedora](https://github.com/curationexperts/bawstun/wiki/Installation:-sql-db-for-Fedora)
* Install Fedora
  * configure
* Install [solr 4.2](https://github.com/curationexperts/bawstun/wiki/Installation:-solr-4.x)
  * configure
* Install ffmpeg
* Install fits 
* Install FTP server
* Install [Redis](https://github.com/curationexperts/bawstun/wiki/Installation:-Redis)
* Install Apache & Passenger 
* Clone the git repo
* Configure the rails application
  * Secret token
  * fits path
  * ffmpeg path
  * ftp download path
  * email
* SELinux settings
* Log rotation
* Firewall to secure Solr and Fedora
