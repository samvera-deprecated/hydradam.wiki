# Notes
You must install ffmpeg largely from source - the package installation will not work with HydraDAM. 
ffmpeg transcodes video and audio files so you can have web-streaming versions of your uploaded content.

# Steps
NOTE: *These instructions have been tested specifically for Centos 6.5 using version 28 of the FFMpeg install guide.*  

1. Set up your library paths before compiling the libraries
    ```shell
export LD_LIBRARY_PATH=/usr/local/lib/
echo $LD_LIBRARY_PATH | sudo tee /etc/ld.so.conf.d/custom-libs.conf
sudo ldconfig
    ```
1. Follow the steps in 'Compilation and Installation' section of the installation guide for your OS exactly  
CentOS: https://trac.ffmpeg.org/wiki/CentosCompilationGuide?version=28  
Ubuntu: https://trac.ffmpeg.org/wiki/UbuntuCompilationGuide?version=90  
1. Confirm that you have installed ffmpeg correctly.  
    1.  Copying an mpeg or mp4 video onto the system.
    1.  Use ffmpeg to render a screenshot from your video into a jpeg file.  Substitue the actual name of your file for 'videofile.name' in the line below.  The resulting jpeg image will be stored in the file named 'test.jpb'.  
`ffmpeg  -itsoffset -4  -i videofile.name -vcodec mjpeg -vframes 1 -an -f rawvideo -s 320x240 test.jpg`  
    1.  Open test.jpg and you should see a screen capture from the beginning of your video.  

# Verification/Validation Steps
1. Confirm ffmpeg by copying a video onto the system, then executing  
`ffmpeg  -itsoffset -4  -i videofile.name -vcodec mjpeg -vframes 1 -an -f rawvideo -s 320x240 test.jpg`  
and you should get a usable jpg file called test.jpg as a result

# Next Step
Proceed to [Install fits](https://github.com/curationexperts/hydradam/wiki/Installation%3A-fits) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation:-Overview) page.