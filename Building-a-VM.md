# Building a Virtual Machine image for HydraDAM
### Pre-requisites
* VitualBox or other virtualization software (these instructions assume VirtualBox, but VMWare, Paralells, or other options should work)
* Centos 6.3 or Ubuntu 12.1 64-bit install image
* Host system with at least 20GB free disk space

# Detailed Instructions
## Step 1 - Create the basic Virtual Machine

1. Start VitualBox Manager
1. Create a new Virtual Machine
1. Give the VM a name of your choice, eg. 'HydraDAM - Demo' - this name only identifies the machine in your VBox Manager, and does not need to match anything elsewhere
1. Choose a type of 'Linux'
1. Choose 'RedHat (64bit)' for Centos or RedHat; 'Ubuntu' for Ubuntu
1. Click 'continue'
1. Allocate 1024-4096 MB of memory depending upon how much physical memory your system has installed (this setting can be adjusted post installation)
1. Click 'continue'
1. Select the option to create a new virtual hard drive
1. Click 'Create'
1. Choose to create a VDI (VirtualBox Disk Image) (any disk type will work, we chose the default for these instructions)
1. Click 'continue'
1. Choose either 'Dynamically allocated' or 'Fixed Size' depending upon how much free disk space you are willing to tie up (if you will be moving your VM image to other physical systems, you may want to choose dynamic to reduce the file size to be copied)
1. Use the default name (match the machine name) unless you have a different local convention
1. Allocate 15GB for the drive
1. Click 'Create' and VirtualBox Manager will show the new Virtual Machine in it's main window

## Step 2 - Install the Operating System, updates, and configure basic tools

1. Click 'Settings' on the VM
2. Select the 'Storage' tab
3. Click the disk icon with a green plus next to "Controller: IDE"
4. Click on 'Choose disk' 
5. Navigate to wherever you have your operating ISO image stored and select it. (the 'Storage Tree' should now show the ISO attached to the IDE controller
6. Select the 'Network' tab
7. Select 'Adapter 1'
8. Set the attachment to 'Bridged Adapter' (use the defaults for all other settings unless you have specific local conventions for Virtual Machines)
9. [optional] Enable the shared clipboard between your host system and VM by selecting the 'General' tab, 'Advanced' section, and setting 'Shared Clipboard' to 'Bidirectional'
10. Click 'OK' to exit the settings configuration
11. Click on the large green 'Start' arrow in the main Virtual Machine manager window to start the VM
12. Depending on your operating system, make the appropriate choice to install the Operating System to the VM hard drive
13. Follow the prompts to install your selected OS (you can usually use the default options)
    1. Give the system the hostname 'hydradam' or follow local convention1
14. Shutdown the system 
`$ sudo shutdown -h 0`
15. From the VirtualBox settings, remove the OS install ISO image attachment from the IDE Controller under the 'Storage Tree'
16. Start the system again
17. Create a default user named 'archivist'
    * For convenience, we add the 'archivist' user to the sudoers list (this may be frowned upon by your local ops staff - if so, follow local convention and/or revoke this setting once the install is complete)
    * `$ su
       # visudo`
    * Add the line `archivist  ALL=(ALL)  NOPASSWD: ALL` and save the changes by hitting '_ESC_:wq'
    * '# exit' to return to the archivist user content
18. Enable the NTP Service
19. Update the system software
    * Centos: `sudo yum update`
    * Ubuntu: `sudo apt-get update; sudo apt-get upgrade`

...Saving here and taking a break while 489 upgrades install...



