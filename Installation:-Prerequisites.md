# Notes
To verify that all the prerequisites have been met prior to installation.

# Steps
1. Use a vm or machine with at least:
     1. 64-bit architecture
     1. 15G of memory
     1. 10G of disk space on the root drive
     1. 30-300G of disk space on a drive mounted at /opt, depending on the files you plan to ingest - low end for images/text, high end for audio/video
1. If using CentOS, use version 6.5 minimal install [CentOS-6.5-x86_64-minimal.iso](http://isoredirect.centos.org/centos/6/isos/x86_64/) from any mirror.
1. If using Ubuntu, use version 12.04 lts (Precise Pangolin) [ubuntu-12.04.3-server-amd64.iso](http://releases.ubuntu.com/precise/).
1. Log in as a regular user (not root).  
1. Use bash as your shell.  
1. Make sure your user has full sudo privileges (with or without password).   
1. Check to be sure that your environment contains a $USER variable.  
`echo $USER` should return your current user name.  
1. Set a $HYDRA_NAME variable to be the name of this hydra head, HydraDAM.
`echo "HYDRA_NAME=hydradam" | sudo tee -a /etc/environment`  
and load it into your shell environment  
`source /etc/environment`  
1. Set the rails environment ($RAILS_ENV) to production  
`echo "RAILS_ENV=production" | sudo tee -a /etc/environment`  
and load that into your shell environment  
`source /etc/environment`  
1. Create the /opt/install directory  
```bash
sudo chown $USER:$USER /opt  
mkdir -p /opt/install
```

# Verification/Validation Steps
`echo $USER` should return your current user name  
`echo $HYDRA_NAME` should return "hydradam"  
`echo $RAILS_ENV` should return "production"

# Next Step
Proceed to [Install Dependencies](https://github.com/curationexperts/hydradam/wiki/Installation%3A-Dependencies) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation%3A-Overview) page.