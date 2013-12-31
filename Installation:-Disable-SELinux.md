We're not SELinux experts, so we've found it easiest to disable SELinux entirely during the installation process.  We've included notes at the end of the installation steps about re-enabling SELinux and setting appropriate configurations for HydraDAM.  

For the purposes of these instructions however, we assume that you have edited your SELinux configuration file as follows:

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

### Test for Success
You can check the status of SELinux using the following command:  
```
sudo sestatus
```
The output from this command should indicate that SELinux is disabled.
