# Notes
Ruby is the language of HydraDAM. Rubygems gives you access to the gems (dependencies, aka other people's code) HydraDAM needs.

# Steps
Ruby:  
Especially on Ubuntu machines, ruby 2.0 may be preinstalled. To test your ruby version:
`which ruby` should return "/usr/local/bin/ruby" and `ruby -v` should return "ruby 2.0.0-p353"

If you don't have ruby 2.0 installed, install it from source, by copying and pasting the block of text below:  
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

After installing ruby, you should both ruby and rubygems installed. Check this by typing:  
1. `ruby -v`  
   The system should return something similar to _ruby 2.0.0p353 (2013-11-22 revision 43784) [x86_64-linux]_  

1. `gem -v`  
   The system should return something similar to _2.0.14_  

If you get an error message or a version older than 2.x, go to the Troubleshooting Guide.

# Validation/Verification Steps
1. Test your ruby and rubygems versions again:  
   1. `which ruby`  
      The system should return something similar to _/usr/local/bin/ruby_  

   1. `ruby -v`  
      The system should return something similar to _ruby 2.0.0p353 (2013-11-22 revision 43784) [x86_64-linux] _  

   1. `which gem`  
      The system should return something similar to _/usr/local/bin/gem_  

   1. `gem -v`  
      The system should return something similar to _2.0.14_  

You must have ruby version 2.0.x and rubygems version 2.x installed to complete these instructions.

# Next Step
Proceed to [Install Java 7](https://github.com/curationexperts/hydradam/wiki/Installation%3A-Java-7) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation:-Overview) page.