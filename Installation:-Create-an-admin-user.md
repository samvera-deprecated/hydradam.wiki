# Notes
You'll need an admin user to review the resque queues and to administer other users' information.

# Steps
1. From the home page of your application, click on the "login" link in the top right corner
1. On the login page, scroll down and click on "Sign up."
1. Enter an email address and a password, confirm the password, and click the "Sign up" button.
1. At the command line, navigate to the home directory of the application code: `cd /opt/$HYDRA_NAME`
1. Open the rails console in production: `rails console production`
1. Select your user `u=User.first` - you should see the details of the user profile, including the email address you used to sign up
1. Make your user an admin: `u.admin=true`
1. Save your user profile: `u.save`
1. Exit the rails console: `exit` - you will return to the regular bash prompt

# Verification/Validation Steps
1. Open a web browser and navigate to _http://yourwebsite/admin/dashboard_ and/or to _http://yourwebsite/admin/queues_. You should see the administrative portals for users and for resque workers.

# Next Step
Proceed to [Set up Resque Pool](https://github.com/curationexperts/hydradam/wiki/Installation%3A-Setup-resque-pool) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation:-Overview) page.