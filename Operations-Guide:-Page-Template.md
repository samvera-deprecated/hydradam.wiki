[Insert description of step/item here]

## Steps
1. Change to the root directory `cd /opt/$HYDRA_NAME`
1. Pull the fresh code from github `git pull`
1. Install/update the gems `bundle --deployment`
1. Migrate the database `RAILS_ENV=production bundle exec rake db:migrate`
1. Restart passenger `touch /opt/$HYDRA_NAME/tmp/restart.txt` 