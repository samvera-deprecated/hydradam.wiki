You must install ffmpeg largely from source - the package installation will not work with bawstun/HydraDAM. Be sure to run "make" without sudo and "make install" with sudo - i.e. each time the instructions say to type `make install` be sure to type `sudo make install`.

1. Remove any packages you may have `sudo apt-get remove ffmpeg x264 libav-tools libvpx-dev libx264-dev`
1. Create a directory for all the ffmpeg libraries `mkdir /opt/ffmpegsource`
1. Move into it before downloading the libraries `cd /opt/ffmpegsource`
1. For CentOS, follow [this compilation guide](http://ffmpeg.org/trac/ffmpeg/wiki/CentosCompilationGuide).
1. If you have trouble with the faac library:  
  1. Try http://stackoverflow.com/questions/4320226/installing-faac-on-linux-getting-errors for hints.  
  1. Simlink the faac executable to where the code expects it: `sudo ln -s /usr/local/lib/libfaac.so.0.0.0 /usr/lib/libfaac.so`
1. Compile ffmpeg with these options:
./configure --enable-gpl --enable-nonfree --enable-libfdk-aac --enable-libmp3lame --enable-libtheora --enable-libvorbis --enable-libvpx --enable-libx264 --enable-libfaa
