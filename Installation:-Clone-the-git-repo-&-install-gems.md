# Notes
The git repo contains the HydraDAM-specific code. The gems contain other people's code that we use in HydraDAM. We are standing on the shoulders of giants here.

# Steps
1. Clone the git repo and change directories  
`cd /opt`  
`git clone git://github.com/curationexperts/hydradam.git ${HYDRA_NAME}`  
`cd $HYDRA_NAME`
1. Check ruby and rubygems  
`ruby -v` should return 2.0.0  
`gem -v` should return 2.0.0 or above.  
If not, look at the [[troubleshooting tips|Installation:-Troubleshooting]] to update your rubygems version and/or uninstall the old ruby version
1. On CentOS, install bundler, rails, rake, and passenger as root. Note: you may see messages about rdoc or ri or other conflicts, which prompt you to overwrite - answer yes. For example:  
     ```Fetching: rdoc-3.12.2.gem (100%)
rdoc's executable "rdoc" conflicts with /usr/bin/rdoc
Overwrite the executable? [yN]  y```
   1. Open a root session `sudo su`
   1. Try `gem -v` again - if you see an older gem version or the message "bash: gem: command not found", add /usr/local/bin to the beginning of the root user's path: `export PATH=/usr/local/bin:$PATH`
   1. Install bundler `gem install bundler --no-rdoc --no-ri`
   1. Install rails `gem install rails --no-rdoc --no-ri`
   1. Install rake `gem install rake --no-rdoc --no-ri`
   1. Install passenger & dependencies  
`gem install daemon_controller`  
`gem install passenger`
   1. Install resque-pool `gem install resque-pool`
   1. Type `exit` to exit the root session and return to your regular shell  
1. Change permissions on the gem directory ``sudo chown -R $USER:$USER /usr/local/lib/ruby/gems/2.0.0/``
1. Install project dependencies for deployment with bundler  
`bundle --deployment`  
This may take a while, but you should see the message "Your bundle is complete" at the end.

# Verification/Validation Steps
1. Stay in your project home directory (/opt/$HYDRA_NAME) and type `bundle exec rails console`. You will see an interactive ruby (irb) prompt.
1. Type `Sufia::VERSION` and hit Enter; the system should return version 3.5.0 or greater.
1. Type exit to return to your regular shell prompt.  

# Next Step
Proceed to [Install and Configure Apache & Passenger](https://github.com/curationexperts/hydradam/wiki/Installation%3A-Apache-%26-Passenger) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation:-Overview) page.