**Error:** Instead of the hydradam home page you see the default apache welcome page when you open a browser.  
**Solution:** Look in /etc/httpd/conf.d/ or /etc/apache/conf.d/ - if you see a file there called welcome.conf, remove it. Passenger should then pick up the slack and serve up the hydradam home page.
