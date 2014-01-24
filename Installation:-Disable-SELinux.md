# Notes
If you leave SELinux running, it will interfere with the mysql customizations and with the web server. If you want to run SELinux on your HydraDAM server, wait until everything else is working and tested, then re-enable SELinux (see link below).

We're not SELinux experts, so we've found it easiest to disable SELinux entirely during the installation process.  We've included notes at the end of the installation steps about re-enabling SELinux and setting appropriate configurations for HydraDAM.  

# Steps
For the purposes of these instructions, we assume that you have edited your SELinux configuration file as follows:

*/etc/sysconfig/selinux*
```text
# This file controls the state of SELinux on the system.
# SELINUX= can take one of these three values:
#       enforcing - SELinux security policy is enforced.
#       permissive - SELinux prints warnings instead of enforcing.
#       disabled - SELinux is fully disabled.
SELINUX=disabled
# SELINUXTYPE= type of policy in use. Possible values are:
#       targeted - Only targeted network daemons are protected.
#       strict - Full SELinux protection.
SELINUXTYPE=targeted
```

I.E. make sure that you have `SELINUX=disabled`

Reboot your system to ensure the change takes effect.  
```shell
sudo shutdown -r 0
```

# Verification/Validation Steps
You can check the status of SELinux using the following command:  
```
sudo sestatus
```
The output from this command should indicate that SELinux is disabled.

# Next Step
Proceed to [Install Ruby 2.0 & rubygems](https://github.com/curationexperts/hydradam/wiki/Installation%3A-Ruby-2.0-%26-rubygems) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation%3A-Overview) page.
