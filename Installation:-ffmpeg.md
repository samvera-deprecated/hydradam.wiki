You must install ffmpeg largely from source - the package installation will not work with bawstun/HydraDAM. 

1. Set up your library paths before compiling the libraries
```
export LD_LIBRARY_PATH=/usr/local/lib/
sudo echo $LD_LIBRARY_PATH | sudo tee /etc/ld.so.conf.d/custom-libs.conf
sudo ldconfig
```
1. The creators of ffmpeg maintain relatively up-to-date compilation guides - we recommend using the appropriate guide for your OS listed below. The guides are designed to be run using normal user privileges except for the final install step in each section - i.e. log-in as regular user to complete the guides, but replace each reference to `# make install` with either `sudo make install` (if your user has sudo privilege) OR `su -c 'make install'` as an alternative.  
Ubuntu: https://ffmpeg.org/trac/ffmpeg/wiki/UbuntuCompilationGuide  
CentOS: http://ffmpeg.org/trac/ffmpeg/wiki/CentosCompilationGuide
Alternate CentOS Installation: http://cumulusclips.org/docs/install-ffmpeg-x264-on-centos/
1. Be sure to install libtheora (under Additional Libraries; for ubuntu  do `sudo apt-get install libtheora-dev`) before configuring/installing ffmpeg.
1. Be sure to install libfaac [ubuntu instructions](http://superuser.com/questions/467774/how-to-install-libfaac-dev), [CentOS instructions](http://pkgs.org/centos-6-rhel-6/linuxtech-x86_64/libfaac-devel-1.28-3.el6.x86_64.rpm.html) before configuring/installing ffmpeg 

NOTES:  

1. The audio codec libraries, Fraunhofer FDK AAC/libfdk_aac and libfaac, are not currently compatible with the GPL. In order to incorporate them into your ffmpeg build, you need to enable the nonfree configure option.  Use the following instead of the configure line included in the compiliation guides
```
./configure --prefix="$HOME/ffmpeg_build" --extra-cflags="-I$HOME/ffmpeg_build/include" --extra-ldflags="-L$HOME/ffmpeg_build/lib" --bindir="$HOME/bin" --extra-libs="-ldl" --enable-gpl --enable-nonfree --enable-libfdk_aac --enable-libmp3lame --enable-libtheora --enable-libvorbis --enable-libvpx --enable-libx264 --enable-libfaac
```
See the [details on the ffmpeg site](http://ffmpeg.org/trac/ffmpeg/wiki/AACEncodingGuide) for further information.  
1. If you get the following error when configuring ffmpeg  
`ERROR: libx264 not found`  
    1. Try running `cd ~/ffmpeg-sources/x264 | sudo ldconfig`
    1. Try re-running the x264 section with the following configure line `./configure --enable-static --prefix=/usr`  
    1. Try re-running the x264 section with the following configure line `./configure --enable-static --disable-opencl`
1. Be sure to add all the libraries to your path with `sudo ldconfig` when you're done
1. Confirm ffmpeg by copying a video onto the system, then executing  
`ffmpeg  -itsoffset -4  -i videofile.name -vcodec mjpeg -vframes 1 -an -f rawvideo -s 320x240 test.jpg`  
and you should get a usable jpg file called test.jpg as a result