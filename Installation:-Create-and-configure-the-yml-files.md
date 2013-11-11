1. Create the .yml files for mysql, fedora, redis, resque-pool, and solr. In the/opt/$PROJECT_NAME/config directory, copy database.yml.sample, fedora.yml.sample, redis.yml.sample, resque-pool.yml.sample, and solr.yml.sample to create database.yml, fedora.yml, redis.yml, resque-pool.yml, and solr.yml files.  
1. Use only the spacebar to create indentation in your yml files - tabs are not allowed in yml syntax. If you see an error like "found token that cannot start any token while scanning for the next token", you very likely have a tab or another illegal character in a yml file.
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