You must install ffmpeg largely from source - the package installation will not work with bawstun/HydraDAM. 

1. Remove any packages you may have  
Ubuntu: `sudo apt-get remove ffmpeg x264 libav-tools libvpx-dev libx264-dev`  
Centos: `sudo yum remove ffmpeg x264 libav-tools libvpx-dev libx264-dev`
1. Create a directory for all the ffmpeg libraries `mkdir /opt/ffmpegsource`
1. Move into it before downloading the libraries `cd /opt/ffmpegsource`
1. The creators of ffmpeg maintain compilation guides - use the appropriate guide for your OS  
be sure to run "make" as a normal user (i.e. without sudo) and "make install" as root - i.e. each time the instructions say `# make install` be sure to type `sudo make install`  
Ubuntu: https://ffmpeg.org/trac/ffmpeg/wiki/UbuntuCompilationGuide  
CentOS: http://ffmpeg.org/trac/ffmpeg/wiki/CentosCompilationGuide
1. If you have trouble with the faac library:  
  1. Try http://stackoverflow.com/questions/4320226/installing-faac-on-linux-getting-errors for hints.  
  1. Simlink the faac executable to where the code expects it: `sudo ln -s /usr/local/lib/libfaac.so.0.0.0 /usr/lib/libfaac.so`
1. Compile ffmpeg with these options:
./configure --enable-gpl --enable-nonfree --enable-libfdk-aac --enable-libmp3lame --enable-libtheora --enable-libvorbis --enable-libvpx --enable-libx264 --enable-libfaa
1. Be sure to add all the libraries to your path with `sudo ldconfig` when you're done
1. Confirm ffmpeg by copying a video onto the system, then executing  
`ffmpeg  -itsoffset -4  -i videofile.name -vcodec mjpeg -vframes 1 -an -f rawvideo -s 320x240 test.jpg`  
and you should get a usable jpg file called test.jpg as a result
