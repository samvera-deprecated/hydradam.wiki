# Notes
The yml files store the confidential information needed to connect the HydraDAM code to the other elements of the system, including fedora, solr, and redis.

# Steps
1. You may review the sample .yml files for mysql, fedora, redis, and solr in the/opt/$HYDRA_NAME/config directory. If you choose to edit them directly, use only the spacebar to create indentation - tabs are not allowed in yml syntax and will trigger a "found token that cannot start any token while scanning for the next token" error.
1. Create a production database.yml file that points to your mysql database:  
```bash
cat > /opt/$HYDRA_NAME/config/database.yml <<EOF
production:  
  adapter: mysql2
  host: localhost
  database: hd_production
  username: hdProd
  password: hdProd
  pool: 5
  timeout: 5000
EOF
```
1. Create a production fedora.yml file that points to your fedora:  
```bash
cat > /opt/$HYDRA_NAME/config/fedora.yml <<EOF
production:
  user: fedoraAdmin
  password: fedoraAdmin
  url: http://127.0.0.1:8080/fedora
EOF
```
1. Create a production redis.yml file that points to your redis server.:  
```bash
cat > /opt/$HYDRA_NAME/config/redis.yml <<EOF
production:
  host: localhost
  port: 6379
EOF
```
1. Create a production solr.yml file that points to your solr:  
```bash
cat > /opt/$HYDRA_NAME/config/solr.yml << EOF
production:
  url: http://127.0.0.1:8080/hydradam/
EOF
```

# Verification Steps
1. `ls -la /opt/$HYDRA_NAME/config` should show (among other files) database.yml, fedora.yml, redis.yml, and solr.yml. To view the contents of each file, use `less filename.yml` (then type q to get out of less).

# Next Step
Proceed to [Configure the Rails Application](https://github.com/curationexperts/hydradam/wiki/Installation%3A-Configure-the-Rails-Application) or proceed to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation:-Overview) page.