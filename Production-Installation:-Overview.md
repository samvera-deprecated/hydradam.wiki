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
1. [[Validate|Installation:-Validate-your-installation]] your installation.  

### Optional Configuration Steps
1. [[Configure email|Operations:-Configure-Email]]
1. [[FTP functionality|Operations:-FTP-functionality]]

### Additional Resources
[[Operations Guide|Operations-Guide]]  
[[Troubleshooting Guide|Troubleshooting-Guide]]  




