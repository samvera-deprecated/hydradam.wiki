1. Set the project name for these instructions  `export PROJECT_NAME='hydradam'`  
NOTE: if you want to call your project directories something else, substitute that for 'hydradam'
1. Clone the git repo and change directories  
`cd /opt`  
`git clone git://github.com/curationexperts/bawstun.git ${PROJECT_NAME}`  
`cd $PROJECT_NAME`
1. Check ruby and rubygems  
`ruby -v` should return 2.0.0  
`gem -v` should return 2.0.0 or above.  
If not, return to the [installation instructions for ruby](https://github.com/curationexperts/bawstun/wiki/Installation:-Ruby-2.0-&-rubygems) to update your rubygems version and/or uninstall the old ruby version
1. On CentOS, install bundler, rails, rake, and passenger as root
   1. Open a root session `sudo su`
   1. Try `gem -v` again - if you see an older gem version or the message "bash: gem: command not found", add /usr/local/bin to the beginning of the root user's path: `export PATH=/usr/local/bin:$PATH`
   1. Install bundler `gem install bundler --no-rdoc --no-ri`
   1. Install rails `gem install rails --no-rdoc --no-ri`
   1. Install rake `gem install rake --no-rdoc --no-ri`
   1. If bundler prompts you about rdoc or ri conflict(s), overwrite the executable(s), for example:  
     ```Fetching: rdoc-3.12.2.gem (100%)
rdoc's executable "rdoc" conflicts with /usr/bin/rdoc
Overwrite the executable? [yN]  y```
   1. Install passenger & dependencies `gem install daemon_controller`  
`gem install passenger`
   1. Recommended option:  install resque-pool `gem install resque-pool`
   1. Type `exit` to exit the root session and return to your regular shell  
1. Check/update bundler's ruby
   1. Check the location of the ruby 2.0.0 installation with `which ruby` - the response will be something like `/usr/local/bin/ruby`
   1. Check the location of bundler script with `which bundle` - the response will be something like `/usr/local/bin/bundle` 
   1. Use the output of the last step to look at the bundler script - for example `less /usr/local/bin/bundle` and make sure the first line - for example `#!/usr/local/bin/ruby` points to the location of the system ruby 2.0.0 installation (the output of `which ruby`) - if not, edit the script and change that line
1. Change permissions on the gem directory ``sudo chown -R `whoami`:`whoami` /usr/local/lib/ruby/gems/2.0.0/``
1. Install project dependencies for deployment with bundler  
`cd /opt/$PROJECT_NAME`  
`bundle --deployment`  
This may take a while, but you should see the message "Your bundle is complete" at the end.