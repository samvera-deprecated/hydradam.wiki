HydraDAM runs on Linux and these production installation instructions have been tested on Ubuntu and CentOS. They may or may not work on other flavors of unix. 

Follow the instructions in the order listed below. We recommend using rvm in single-user development environments, however native installation of ruby in production environments is preferred because of complexities that can arise when using rvm under multiple user contexts. 

# Steps
1. Set up [[prerequisites|Installation:-Prerequisites]] for these instructions.
1. Install [[dependencies|Installation:-Dependencies]] (development tools & libraries).
1. (CentOS Only) [[Disable SELinux|Installation:-(CentOS-Only)-Disable-SELinux]].
1. Install [[Ruby 2.0 and Rubygems 2.0|Installation:-Ruby-2.0-&-rubygems]].
1. Install [[Java 7|Installation:-Java-7]].
1. Install [[Tomcat|Installation:-Tomcat]]. 
1. Install a [[sql db for Fedora|Installation:-sql-db-for-Fedora]].
1. Install [[Fedora|Installation:-Fedora]].
1. Install [[solr 4.2|Installation:-solr-4.2]].
1. Install [[Redis|Installation:-Redis]].
1. Install [[ffmpeg|Installation:-ffmpeg]].
1. Install [[fits|Installation:-fits]].
1. Clone the [[git repo & install gems|Installation:-Clone-the-git-repo-&-install-gems]].
1. Install & configure [[Apache & Passenger|Installation:-Apache-&-Passenger]].
1. Create the [[production sql database|Installation:-Create-the-production-database]]. 
1. Create and configure the [[yml files|Installation:-Create-and-configure-the-yml-files]].
1. Configure the [[rails application|Installation:-Configure-the-Rails-Application]].
1. Create an [[admin user|Installation:-Create-an-admin-user]].
1. Set up [[resque pool|Installation:-Setup-resque-pool]].
1. [Validate](https://github.com/curationexperts/hydradam/wiki/Installation:-Validate-your-installation) your installation.

Troubleshooting: finding the [[logs|Finding-the-logs]], administering [[solr|Administering-Solr]], administering [[fedora|Administering-Fedora]], administering [[resque-pool|Administering-resque-pool]]

Enhancements/Additions

1. Log rotation - you may want to rotate the [[logs|Finding-the-logs]] for mysql, tomcat, fedora, apache, and the application
1. Enable/configure email for password resets
1. Firewall to secure Solr and Fedora
1. Add [[FTP functionality|Installation:-FTP-functionality]] Ftp allows you to upload files larger than the http transfer limit. Large video files generally must be uploaded via ftp.
1. (CentOS) Incorporating [[SELinux|Installation:-Incorporating-SELinux]] SELinux offers filesystem security by enforcing rules on CentOS servers. In its default configuration, SELinux will interfere with HydraDAM. You'll need to configure it to allow the processes HydraDAM needs if you want to use it on your HydraDAM server.