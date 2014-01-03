**Error:** Instead of the hydradam home page you see the default apache welcome page when you open a browser.  
**Solution:** Look in /etc/httpd/conf.d/ or /etc/apache/conf.d/ - if you see a file there called welcome.conf, remove it. Passenger should then pick up the slack and serve up the hydradam home page.
**Error:** Wrong ruby or rubygems version.
May be an issue with gem -v vs. sudo gem -v in centos. Document this.
The most reliable way to install rubygems is to start with your package manager, but you need to complete some extra steps to get the current/correct version.  
Ubuntu: sudo apt-get install rubygems  
CentOS: sudo yum install rubygems  
Check the version with `gem -v` - if the version is 2.x, you're ready.  

If the rubygems version is earlier than 2.x, you must fix your ruby and rubygems versions before continuing!

1. Update rubygems with `sudo gem update --system`
1. Old rubygems packages also install old ruby packages. Remove the old ruby with `sudo yum remove ruby`. 
