1. Create the .yml files for mysql, fedora, redis, resque-pool, and solr. In the/opt/$PROJECT_NAME/config directory, copy database.yml.sample, fedora.yml.sample, redis.yml.sample, resque-pool.yml.sample, and solr.yml.sample to create database.yml, fedora.yml, redis.yml, resque-pool.yml, and solr.yml files.  
1. Edit the database.yml file and change the production section so it points to your sql database. If you've followed the instructions here, it should read:  
`production:`  
`  adapter: mysql2`  
`  host: localhost`  
`  database: yourproductiondb_name`  
`  username: yourmysqlappusername`  
`  password: yourmysqlapppw`  
`  pool: 5`  
`  timeout: 5000`  
1. Edit the fedora.yml file and change the production section so it points to your fedora. If you've followed the Install Fedora instructions here, it should read:  
`production:`  
`  user: fedoraAdmin`  
`  password: fedoraAdmin`  
`  url: http://127.0.0.1:8080/fedora`  
1. Edit the redis.yml file and add a production section that points to your redis server. If you've followed the Install Redis instructions here, it should read:  
`production:`  
`  host: localhost`  
`  port: 6379`  
1. Edit the resque-pool.yml file and define the workers and their queues. A good starting point for resque-pool would be:  
`video: 2`  
`"audio,audit,batch_update,characterize,event,ingest,templates,unzip,video": 2`  
This reserves two workers for the video queue and shares 2 workers among all queues.
1. Edit the solr.yml file and add a production section that points to your solr. If you've followed the Install Solr instructions here, it should read:  
`production:`  
`  url: http://127.0.0.1:8080/hydradam/`
1. Enable the secret token for the site: 
   1. Generate a string for the secret token with
`cd /opt/$PROJECT_NAME && rake secret`  
   1. Copy /opt/$PROJECT_NAME/config/initializers/secret_token.rb.sample to /opt/$PROJECT_NAME/config/initializers/secret_token.rb and replace the sample string with the string you just generated. 
1. Enable a different secret token for devise (user authentication):
   1. Generate a second string for a different secret token with
`cd /opt/$PROJECT_NAME && rake secret`  
   1. Copy /opt/$PROJECT_NAME/config/initalizers/devise.rb.sample to /opt/$PROJECT_NAME/config/initializers/devise.rb and replace the sample string with the string you just generated.  
1. Symlink the solrconfig.xml and schema.xml files from the application into solr:
`sudo ln -sf /opt/$PROJECT_NAME/solr_conf/conf/schema.xml /opt/solr/$PROJECT_NAME/collection1/conf/schema.xml`
`sudo ln -sf /opt/$PROJECT_NAME/solr_conf/conf/solrconfig.xml /opt/solr/$PROJECT_NAME/collection1/conf/solrconfig.xml`
1. Set the fits path: Edit /opt/$PROJECT_NAME/config/initializers/sufia.rb and configure the path to fits:
  `config.fits_path = Rails.env.production? ? '/usr/local/bin/fits.sh' : "fits.sh" ` 
1. Create and configure the temporary directory for transcoding - the default setting is /opt/bawstun_tmp, set in /opt/bawstun/config/initializers/sufia.rb `sudo mkdir /opt/bawstun_tmp`
1. Give the apache user ownership of the temporary transcoding directory: 
Ubuntu: `sudo chown www-data:www-data /opt/bawstun_tmp`  
CentOS: `sudo chown apache:apache /opt/bawstun_tmp`
1. Set the storage manager for your application: Edit /opt/$PROJECT_NAME/config/application.rb and configure the storage manager:  
if you're using an HSM, you want  
`config.storage_manager = 'SamfsStorageManager'`  
if you're using the local filesystem, you want  
`config.storage_manager = 'NullStorageManager'`
1. Prepare the databases & assets  
`cd /opt/$PROJECT_NAME`  
`RAILS_ENV=production rake db:migrate`  
`rake assets:precompile`
1. Restart tomcat  
Ubuntu: `sudo service tomcat7 restart`  
CentOS: `sudo service tomcat6 restart`
1. Restart apache  
Ubuntu: `sudo service apache2 restart`  
CentOS: `sudo service httpd restart`
1. Open a browser and navigate to the home page
