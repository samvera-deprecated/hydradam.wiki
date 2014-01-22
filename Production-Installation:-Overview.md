# Prerequisites
HydraDAM runs on Linux and these production installation instructions have been tested on Ubuntu and CentOS. They may or may not work on other flavors of unix. 

Follow the instructions in the order listed below. We recommend using rvm in single-user development environments, however native installation of ruby in production environments is preferred because of complexities that can arise when using rvm under multiple user contexts. 

# Steps
1. Set up [[prerequisites|Installation:-Prerequisites]] for these instructions.
1. Install [[dependencies|Installation:-Dependencies]] (development tools & libraries).
1. (CentOS) [[Disable SELinux|Installation:-Disable-SELinux]].
1. Install [[ruby 2.0 and rubygems 2.0|Installation:-Ruby-2.0-&-rubygems]].
1. Install [[java 7|Installation:-Java-7]].
1. Install [[Tomcat|Installation:-Tomcat]]. 
1. Install a [[sql db for Fedora|Installation:-sql-db-for-Fedora]].
1. Install [[Fedora|Installation:-Fedora]].
1. Install [[solr 4.2|Installation:-solr-4.2]].
1. Install [[Redis|Installation:-Redis]].
1. Install [[ffmpeg|Installation:-ffmpeg]] ffmpeg transcodes video and audio files so you can have web-streaming versions of your uploaded content.
1. Install [[fits|Installation:-fits]] Fits retrieves xml metadata from the files you upload to hydraDAM, which is a painless way to harvest pre-existing metadata like file type.
1. Clone the [[git repo & install gems|Installation:-Clone-the-git-repo-&-install-gems]] The git repo contains the hydradam-specific code. The gems contain other people's code that we use in hydraDAM. We are standing on the shoulders of giants here.
1. Install & configure [[Apache & Passenger|Installation:-Apache-&-Passenger]] Apache and Passenger work together to serve up the hydraDAM web pages. Apache is the generic web server; passenger (https://www.phusionpassenger.com/) manages the multiple processes hydraDAM (a ruby on rails app) generates.
1. Create the [[production sql database|Installation:-Create-the-production-database]] The production database stores user data and other information related to hydraDAM. 
1. Create and configure the [[yml files|Installation:-Create-and-configure-the-yml-files]] The yml files store the confidential information needed to connect the hydradam code to the other elements of the system, including fedora, solr, and redis.
1. Configure the [[rails application|Installation:-Configure-the-Rails-Application]] to make sure all the parts of the system are working together. This step includes the secret token, the fits path, solr configuration, the temporary transcoding directory, storage management, and more.
1. Create an [[admin user|Installation:-Create-an-admin-user]] You'll need an admin user to review the resque queues and to administer other users' information.
1. Set up [[resque pool|Installation:-Setup-resque-pool]] Resque-pool starts and manages a pool of resque workers that handle jobs like transcoding video files and retrieving metadata with fits, so your users can move on to the next page or the next upload while their jobs are in process.
1. Test your installation:
     1. Open a browser, navigate to the home page of your application, and log in
     1. Click on the Upload button (right side of screen)
     1. Click on Select files . .  .
     1. In the popup window, select a file from your local drive and click OK
     1. Click on Start upload - once the file is uploaded, you'll see the Apply Metadata screen
     1. Change the Title if desired, select a Resource Type, enter a Keyword, enter a Creator, and select a license in the Rights section
     1. Scroll down and click Save - the resque workers will begin transcoding - if you've uploaded a large file, this may take some time
     1. Use the dropdown in the upper right corner to move to your Dashboard
     1. Select your object and confirm that your metadata is correct
     1. Test the Download and Edit links
     1. Celebrate! You have a working HydraDAM

Troubleshooting: finding the [[logs|Finding-the-logs]], administering [[solr|Solr-Admin]], administering [[fedora|Administering-Fedora]], administering [[resque-pool|Administering-resque-pool]]

Enhancements/Additions

1. Log rotation - you may want to rotate the [[logs|Finding-the-logs]] for mysql, tomcat, fedora, apache, and the application
1. Enable/configure email for password resets
1. Firewall to secure Solr and Fedora
1. Add [[FTP functionality|Installation:-FTP-functionality]] Ftp allows you to upload files larger than the http transfer limit. Large video files generally must be uploaded via ftp.
1. (CentOS) Incorporating [[SELinux|Installation:-Incorporating-SELinux]] SELinux offers filesystem security by enforcing rules on CentOS servers. In its default configuration, SELinux will interfere with hydradam. You'll need to configure it to allow the processes hydradam needs if you want to use it on your hydradam server.
