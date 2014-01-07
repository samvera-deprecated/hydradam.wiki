1. You may review the sample .yml files for mysql, fedora, redis, and solr in the/opt/$PROJECT_NAME/config directory. If you choose to edit them directly, use only the spacebar to create indentation - tabs are not allowed in yml syntax and will trigger a "found token that cannot start any token while scanning for the next token" error.
1. Create a production database.yml file that points to your mysql database:  
```bash
cat > database.yml <<EOF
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
cat > fedora.yml <<EOF
production:
  user: fedoraAdmin
  password: fedoraAdmin
  url: http://127.0.0.1:8080/fedora
EOF
```
1. Create a production redis.yml file that points to your redis server.:  
```bash
cat > redis.yml <<EOF
production:
  host: localhost
  port: 6379
EOF
```
1. Create a production solr.yml file that points to your solr:  
```bash
cat > solr.yml << EOF
production:
  url: http://127.0.0.1:8080/hydradam/
EOF
```