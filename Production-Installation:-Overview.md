HydraDAM (aka bawstun) runs on Linux. Our production installation instructions have been tested on Ubuntu and CentOS. They may or may not work on other flavors of unix. Please follow the instructions in order as listed here.  While we recommend using rvm in single-user development environments, we prefer native installation of ruby in production environments because of complexities that can arise when using RVM under multiple user contexts. This documentation doesn't cover rvm directly, though it does include some hints for rvm users.

1. Set up [prerequisites](https://github.com/curationexperts/bawstun/wiki/Installation:-Prerequisites) for these instructions.
1. Install [dependencies](https://github.com/curationexperts/bawstun/wiki/Installation:-Dependencies) (development tools & libraries)
1. (CentOS) [Disable SELinux](https://github.com/curationexperts/bawstun/wiki/Installation:-Disable-SELinux)
1. Install [ruby 2.0 and rubygems 2.0](https://github.com/curationexperts/bawstun/wiki/Installation:-Ruby-2.0-&-rubygems)
1. Install [java 7](https://github.com/curationexperts/bawstun/wiki/Installation:-Java-7)
1. Install [Tomcat](https://github.com/curationexperts/bawstun/wiki/Installation:-Tomcat)
1. Install a [sql db for Fedora](https://github.com/curationexperts/bawstun/wiki/Installation:-sql-db-for-Fedora)
1. Install [Fedora](https://github.com/curationexperts/bawstun/wiki/Installation:-Fedora)
1. Install [solr 4.2](https://github.com/curationexperts/bawstun/wiki/Installation:-solr-4.2)
1. Install [Redis](https://github.com/curationexperts/bawstun/wiki/Installation:-Redis)
1. Install [ffmpeg](https://github.com/curationexperts/bawstun/wiki/Installation:-ffmpeg)
1. Install [fits](https://github.com/curationexperts/bawstun/wiki/Installation:-fits) 
1. Install & configure [Apache & Passenger](https://github.com/curationexperts/bawstun/wiki/Installation:-Apache-&-Passenger)
1. Clone the [git repo & install gems](https://github.com/curationexperts/bawstun/wiki/Installation:-Clone-the-git-repo-&-install-gems)
1. Create the [production sql database](https://github.com/curationexperts/bawstun/wiki/Installation:-Create-the-production-database)
1. Create and configure the [yml files](https://github.com/curationexperts/bawstun/wiki/Installation:-Create-and-configure-the-yml-files)
1. Configure the [rails application](https://github.com/curationexperts/bawstun/wiki/Installation:-Configure-the-Rails-Application), including the secret token, the fits path, solr configuration, the temporary transcoding directory, storage management, and more.
1. Create an [admin user](https://github.com/curationexperts/bawstun/wiki/Installation:-Create-an-admin-user)
1. Start [resque workers](https://github.com/curationexperts/bawstun/wiki/Installation:-Start-resque-workers)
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

Troubleshooting: finding the [logs](https://github.com/curationexperts/bawstun/wiki/Where-are-the-logs%3F), administering [solr](https://github.com/curationexperts/bawstun/wiki/Solr-Admin), administering [fedora](https://github.com/curationexperts/bawstun/wiki/Fedora-Admin), administering [resque-pool](https://github.com/curationexperts/bawstun/wiki/Administering-resque-pool)

Enhancements/Additions

1. Log rotation - you may want to rotate the [logs](https://github.com/curationexperts/bawstun/wiki/Where-are-the-logs%3F) for mysql, tomcat, fedora, apache, and the application
1. Enable/configure email for password resets
1. Firewall to secure Solr and Fedora
1. Add [FTP functionality](https://github.com/curationexperts/bawstun/wiki/Installation:-FTP-functionality)
1. (CentOS) Incorporating [SELinux](https://github.com/curationexperts/bawstun/wiki/Installation:-Incorporating-SELinux)
