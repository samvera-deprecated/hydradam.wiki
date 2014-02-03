# Notes
Fits retrieves xml metadata from the files you upload to HydraDAM, which is a painless way to harvest pre-existing metadata like file type.

# Steps
1. Change to the install directory `mkdir -p /opt/install && cd /opt/install`  
1. Get fits `wget http://fits.googlecode.com/files/fits-0.6.2.zip`
1. Install fits.sh	 
`unzip fits-0.6.2.zip`  
`sudo chmod +x fits-0.6.2/fits.sh`  
`sudo cp -r fits-0.6.2/* /usr/local/bin/`
1. Simlink fits to fits.sh  
`sudo ln -s /usr/local/bin/fits.sh /usr/local/bin/fits`  
1. Confirm fits. Typing `fits` should return “Invalid CLI options” and the fits usage notes. You can test your fits installation on the test.jpg you created when you tested ffmpeg: `fits –i test.jpg` should return a bunch of xml about your screenshot. 
1. Troubleshoot fits as necessary. If you get “command not found”, try `echo $PATH` – if /usr/local/bin is not included, add it to the relevant user’s bash_profile. 
For more info, see [the fits documentation](http://code.google.com/p/fits/)

# Verification/Validation Steps

# Next Step
Proceed to [Clone the git repo & install gems](https://github.com/curationexperts/hydradam/wiki/Installation%3A-Clone-the-git-repo-%26-install-gems) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation:-Overview) page.