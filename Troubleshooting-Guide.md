1.    [When configuring ffmpeg] (#When configuring ffmpeg)
      * [libx264 not found] (#libx264 not found)  
      * 
1.    [When using fits] (#When using fits)
      * [command not found] (#command not found)

Troubleshooting: finding the [[logs|Finding-the-logs]], administering [[solr|Administering-Solr]], administering [[fedora|Administering-Fedora]], administering [[resque-pool|Administering-resque-pool]]

<h2 id ="When configuring ffmpeg">When configuring ffmpeg</h2>   
<h4 id ="libx264 not found">ERROR: libx264 not found</h4>   
  1. Double-check that you ran the x264 section with the following configure line `./configure --enable-static --disable-opencl`  
  1. Try running `cd ~/ffmpeg-sources/x264 | sudo ldconfig`  
  1. Try re-running the x264 section with the following configure line `./configure --enable-static --prefix=/usr`  

<h2 id ="When using fits">When using fits</h2>
<h4 id="command not found">command not found</h4>
  Type `echo $PATH` – if /usr/local/bin is not included, add it to the relevant user’s bash_profile. 
  For more info, see [the fits documentation](http://code.google.com/p/fits/)  

**Error:** Instead of the hydradam home page you see the default apache welcome page when you open a browser.  
**Solution:** Look in /etc/httpd/conf.d/ or /etc/apache/conf.d/ - if you see a file there called welcome.conf, remove it. Passenger should then pick up the slack and serve up the hydradam home page.  
**Error:** Instead of the hydradam home page you see an error page saying "found token that cannot start any token while scanning for the next token"  
**Solution:** Check your yml files - you have a tab or another illegal character in one of your yml files. Use only the spacebar to create indentation in your yml files - tabs are not allowed in yml syntax.  
**Error:** Fedora installation fails with a message "ERROR: Installation failed: (localhost): Name or service not known"  
**Solution:** Something is wrong with your hostname. On one centos image the /etc/hosts file had an extra tab between "127.0.0.1" and "localhost.localdomain localhost", which caused this error.
**Error:** Wrong ruby or rubygems version.  
**Solution:** May be an issue with gem -v vs. sudo gem -v in centos. Document this.
The most reliable way to install rubygems is to start with your package manager, but you need to complete some extra steps to get the current/correct version.  
Ubuntu: sudo apt-get install rubygems  
CentOS: sudo yum install rubygems  
Check the version with `gem -v` - if the version is 2.x, you're ready.  

If the rubygems version is earlier than 2.x, you must fix your ruby and rubygems versions before continuing!

1. Update rubygems with `sudo gem update --system`
1. Old rubygems packages also install old ruby packages. Remove the old ruby with `sudo yum remove ruby`.   
1. Then check bundler's ruby and update it if necessary:
   1. Check the location of the ruby 2.0.0 installation with `which ruby` - the response will be something like `/usr/local/bin/ruby`
   1. Check the location of bundler script with `which bundle` - the response will be something like `/usr/local/bin/bundle` 
   1. Use the output of the last step to look at the bundler script - for example `less /usr/local/bin/bundle` and make sure the first line - for example `#!/usr/local/bin/ruby` points to the location of the system ruby 2.0.0 installation (the output of `which ruby`) - if not, edit the script and change that line

**Error:**  
Mysql doesn't have the right character set.  

**Solution:**  

**MySQL version 5.1 and lower:** Copy and paste the following block to the end of the `/etc/mysql/my.cnf` file  

```  
[mysql]  
default-character-set=utf8  
```  

**MySQL version 5.2 to 5.4:** Copy and paste the following block into your terminal window and hit enter  

```  
cat << EOF | sudo tee /etc/mysql/conf.d/utf8_charset.cnf  
[mysqld]   
default-character-set=utf8   
[client]   
default-character-set=utf8   
EOF  
```  

**Error**  
MySQL doesn't have the right default storage engine.  

**Solution**  
    Edit `/etc/mysql/my.cnf` and set default storage to InnoDB with:  
       `default-storage-engine=InnoDB`  