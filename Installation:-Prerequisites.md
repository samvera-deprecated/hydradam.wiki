Before you begin installing anything, you should:

1. Log in as a regular user (not root).  
1. Use bash as your shell.  
1. Make sure your user has full sudo privileges (with or without password).   
1. Check to be sure that your environment contains a $USER variable.  
`echo $USER` should return your current user name.  
1. Set a $HYDRA_NAME variable to be the name of this hydra head, hydradam.
`echo "HYDRA_NAME=hydradam" | sudo tee -a /etc/environment`  
and load it into your shell environment  
`source /etc/environment`  
1. Set the rails environment to production  
`echo "RAILS_ENV=production" | sudo tee -a /etc/environment`  
and load that into your shell environment  
`source /etc/environment`  
1. Create the /opt/install directory  
```bash
sudo chown $USER:$USER /opt  
mkdir -p /opt/install
```

Test:  
`echo $USER` should return your current user name  
`echo $HYDRA_NAME` should return "hydradam"
`echo $RAILS_ENV` should return "production"