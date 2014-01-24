# Notes
Ruby is the language of HydraDAM. Rubygems gives you access to the gems (dependencies, aka other people's code) HydraDAM needs.

# Steps
Ruby:  
Especially on Ubuntu machines, ruby 2.0 may be preinstalled. To test your ruby version:
`which ruby` should return "/usr/local/bin/ruby" and `ruby -v` should return "ruby 2.0.0-p353"

If you don't have ruby 2.0 installed, install it from source:  
```bash
cd /opt/install
wget http://ftp.ruby-lang.org/pub/ruby/2.0/ruby-2.0.0-p353.tar.gz  
tar xvzf ruby-2.0.0-p353.tar.gz  
cd ruby-2.0.0-p353  
./configure  
make  
sudo make install  
cd /opt
```

After installing ruby, you should both ruby and rubygems installed. Check this with:  
`ruby -v`  
`gem -v`  
If you get an error message or a version older than 2.x, go to the Troubleshooting Guide.

# Validation/Verification Steps
1. Test your ruby and rubygems versions again:  
`which ruby`  
`ruby -v`  
`which gem`  
`gem -v`  
You must have ruby version 2.0.x and rubygems version 2.x.

# Next Step
Proceed to [Install Java 7](https://github.com/curationexperts/hydradam/wiki/Installation%3A-Java-7) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation:-Overview) page.