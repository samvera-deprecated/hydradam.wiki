Ruby:  
Especially on Ubuntu machines, ruby 2.0 may be preinstalled. To test your ruby version:
`which ruby` should return "/usr/local/bin/ruby" and `ruby -v` should return "ruby 2.0.0-p353"

To install ruby 2.0 from source:  
`wget http://ftp.ruby-lang.org/pub/ruby/2.0/ruby-2.0.0-p353.tar.gz`  
`tar xvzf ruby-2.0.0-p353.tar.gz`  
`cd ruby-2.0.0-p353`  
`./configure`  
`make`  
`sudo make install`  
`cd ..`

If you're using rvm:
Install with `rvm install ruby 2.0`, select with `rvm use 2.0` and test with `rvm current`, which should return "ruby 2.0.0-p353".

Rubygems:  
If you're not using rvm, the most reliable way to install rubygems is to start with your package manager, but you need to complete some extra steps to get the current/correct version.  
Ubuntu: sudo apt-get install rubygems  
CentOS: sudo yum install rubygems  
Check the version with `gem -v` - if the version is 2.0, you're ready.  

If the rubygems version is earlier than 2.0, you must fix your ruby and rubygems versions before continuing!

1. Update rubygems with `sudo gem update --system`
1. Old rubygems packages also install old ruby packages. Remove the old ruby with `sudo yum remove ruby`. 

### Test for Success

1. Test your ruby and rubygems versions again:  
`which ruby`  
`ruby -v`  
`gem -v`  
You must have ruby version 2.0.0 and rubygems version 2.0.