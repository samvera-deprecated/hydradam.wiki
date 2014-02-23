# Notes
Configure the Rails Application to make sure that all the parts of the system are working together. This step includes the secret token, the Fits path, Solr configuration, the temporary transcoding directory, storage management, and more.

# Steps
1. Enable the secret token for the site by completing the steps below.  
   1. Generate a string for the secret token by entering the command `cd /opt/$HYDRA_NAME && bundle exec rake secret` in the terminal window.  
   1. Copy /opt/$HYDRA_NAME/config/initializers/secret_token.rb.sample to /opt/$HYDRA_NAME/config/initializers/secret_token.rb by entering the command `cp /opt/$HYDRA_NAME/config/initializers/secret_token.rb.sample /opt/$HYDRA_NAME/config/initializers/secret_token.rb`.  
   1. Edit `secret_token.rb` and replace the sample string with the string you just generated.  

1. Enable a different secret token for devise (user authentication) by completing the steps below.  
   1. Generate a second string for a different secret token by entering the command `cd /opt/$HYDRA_NAME && bundle exec rake secret`.  
   1. Copy /opt/$HYDRA_NAME/config/initializers/devise.rb.sample to /opt/$HYDRA_NAME/config/initializers/devise.rb and replace the sample string with the string you just generated.  
 
1. Symlink the solrconfig.xml and schema.xml files from the application into Solr by entering the commands:
   ```shell  
    sudo ln -sf /opt/$HYDRA_NAME/solr_conf/conf/schema.xml /opt/solr/$HYDRA_NAME/collection1/conf/schema.xml  
    sudo ln -sf /opt/$HYDRA_NAME/solr_conf/conf/solrconfig.xml /opt/solr/$HYDRA_NAME/collection1/conf/solrconfig.xml  
    ```  

1. Set the Fits path _edit /opt/$HYDRA_NAME/config/initializers/sufia.rb_ and configure the path to Fits by entering the command `config.fits_path = Rails.env.production? ? '/usr/local/bin/fits.sh' : "fits.sh" `  

1. Create and configure the temporary directory for transcoding to use the default directory by entering the command `mkdir /opt/hydradam_tmp`.  
  To use a different directory name, edit /opt/$HYDRA_NAME/config/initializers/sufia.rb and change the config.temp_file_base setting to your preferred name, then create your directory. The temporary transcoding directory should be owned by $USER.  

1. To set the storage manager for your application edit /opt/$HYDRA_NAME/config/application.rb and configure the storage manager as follows.    
   1. If you're using an HSM, use the command `config.storage_manager = 'SamfsStorageManager'`.  
   1. If you're using the local filesystem, use the command `config.storage_manager = 'NullStorageManager'`.  

1. Prepare the databases & assets by entering the commands:  
   ```shell  
   cd /opt/$HYDRA_NAME  
   RAILS_ENV=production bundle exec rake db:migrate  
   RAILS_ENV=production bundle exec rake assets:precompile  

1. Make the Apache user own the passenger temp and xsendfile directories using the command  
Ubuntu: `sudo chown www-data:www-data /opt/passenger_temp /opt/xsendfile`  
CentOS: `sudo chown apache:apache /opt/passenger_temp /opt/xsendfile`  

1. Restart tomcat using the command    
Ubuntu: `sudo service tomcat7 restart`  
CentOS: `sudo service tomcat6 restart`  

1. Restart apache using the command  
Ubuntu: `sudo service apache2 restart`  
CentOS: `sudo service httpd restart`  

# Verification Steps
1. Open a browser and navigate to the home page of your application. You should see the default HydraDAM home page.

# Next Step
Proceed to [[Create an Admin User|Installation:-Create-an-admin-user]] or return to the [[Overview|Production-Installation:-Overview]] page.