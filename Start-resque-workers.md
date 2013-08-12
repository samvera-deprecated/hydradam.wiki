```
cd /opt/$PROJECT_NAME
resque-pool --daemon --environment production
```
To troubleshoot resque-pool issues, check resque-pool.stderr.log and resque-pool.stdout.log, found in /opt/$PROJECT_NAME/log/.