# Notes
You'll need to create an admin user to review the Resque queues and to administer other users' information.

# Steps
1. From the home page of your application, click the "Login" link in the top right corner of the screen.  

1. On the login page, scroll down and click "Sign up."  

1. Enter an email address and a password, confirm the password, and click "Sign up".  

1. In the terminal window, navigate to the home directory of the application by entering the command `cd /opt/$HYDRA_NAME`.  

1. Open the rails console in production by entering the command `rails console production`.  

1. Select your user by entering the command `u=User.first`. The results should show the details of the user profile, including the email address you used to sign up.  

1. Make your user an admin by entering the command `u.admin=true`.  

1. Save your user profile by entering the command `u.save`.  

1. Exit the rails console by typing `exit` which will return you to the main terminal window.

# Verification Steps
1. Open a web browser and navigate to _http://yourwebsite/admin/dashboard_ and/or to _http://yourwebsite/admin/queues_. You should see the administrative portals for users and for Resque workers.

# Next Step
Proceed to [[Set up Resque Pool|Installation:-Setup-resque-pool]] or return to the [[Overview|Production-Installation:-Overview]] page.