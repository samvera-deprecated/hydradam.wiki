Ruby:  
Especially on Ubuntu machines, ruby 2.0 may be preinstalled. To test your ruby version:
`which ruby` should return "/usr/local/bin/ruby" and `ruby -v` should return "ruby 2.0.0-p0"

To install ruby 2.0 from source:  
`wget http://ftp.ruby-lang.org/pub/ruby/2.0/ruby-2.0.0-p0.tar.gz`  
`tar xvzf ruby-2.0.0-p0.tar.gz`  
`cd ruby-2.0.0-p0`  
`./configure`  
`make`  
`sudo make install`  
`cd ..`

If you're using rvm:
Install with `rvm install ruby 2.0`, select with `rvm use 2.0` and test with `rvm current`, which should return "ruby 2.0.0-p0".

rubygems:
If you're not using rvm, the most reliable way to install the correct version of rubygems is to start with your package manager.  
Ubuntu: sudo apt-get install rubygems  
CentOS: sudo yum install rubygems  
Check the version with `gem -v` - if the version is 2.0, you're ready.  
If the version is earlier than 2.0, you'll need to update rubygems and also remove the old package ruby that was installed with the old rubygems version. Update rubygems with `sudo gem update --system` and remove the old ruby with `sudo yum remove ruby`. Then test your ruby and rubygems versions again:  
`which ruby`  
`ruby -v`  
`gem -v`