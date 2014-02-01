# Notes
You must install ffmpeg largely from source - the package installation will not work with HydraDAM. 
ffmpeg transcodes video and audio files so you can have web-streaming versions of your uploaded content.

# Steps
## HydraDAM-specific instructions for ffmpeg installation on Centos 6.5:  
NOTE: *These instructions have been tested specifically for Centos 6.5 using version 28 of the FFMpeg install guide.*  

1. Set up your library paths before compiling the libraries
```shell
export LD_LIBRARY_PATH=/usr/local/lib/
echo $LD_LIBRARY_PATH | sudo tee /etc/ld.so.conf.d/custom-libs.conf
sudo ldconfig
```
1. Follow the steps in 'Compilation and Installation' section of the Centos installation guide exactly  
https://trac.ffmpeg.org/wiki/CentosCompilationGuide?version=28
1. Confirm that you have installed ffmpeg correctly.  
    1.  Copying an mpeg or mp4 video onto the system.
    1.  Use ffmpeg to render a screenshot from your video into a jpeg file.  Substitue the actual name of your file for 'videofile.name' in the line below.  The resulting jpeg image will be stored in the file named 'test.jpb'.  
`ffmpeg  -itsoffset -4  -i videofile.name -vcodec mjpeg -vframes 1 -an -f rawvideo -s 320x240 test.jpg`  
    1.  Open test.jpg and you should see a screen capture from the beginning of your video.  
 
<br/><br/>
***

## [Previous version] HydraDAM-specific instructions for ffmpeg installation:  
You must install ffmpeg largely from source - the package installation will not work with HydraDAM. Installation for HydraDAM differs slightly from the standard ffmpeg compilation guides, so **read through this page before beginning your compilation guide, and keep this page open as you work through the compilation sequence**.  Standard compilation guides (with thanks to the creators of ffmpeg for maintaining relatively up-to-date compilation guides!):  
Ubuntu: https://ffmpeg.org/trac/ffmpeg/wiki/UbuntuCompilationGuide  
CentOS: http://ffmpeg.org/trac/ffmpeg/wiki/CentosCompilationGuide [Alternate Centos Instructions][1]  
1. Set up your library paths before compiling the libraries
```
export LD_LIBRARY_PATH=/usr/local/lib/
sudo echo $LD_LIBRARY_PATH | sudo tee /etc/ld.so.conf.d/custom-libs.conf
sudo ldconfig
```
2. You will need nine libraries:  
     1. yasm (from source)  
     1. x264 (from source - use the following instead of the configure line included in the compiliation guides: `./configure --enable-static --disable-opencl`)  
     1. fdk-aac (from source)  
     1. libmp3lame (package Ubuntu: libmp3lame-dev)  
     1. libvpx (from source)  
     1. libtheora (package) for ubuntu `sudo apt-get install libtheora-dev` for CentOS see the Additional Libraries section  
     1. libvorbis (package Ubuntu: libvorbis-dev) 
     1. libfaac (multiverse package) [ubuntu instructions](http://superuser.com/questions/467774/how-to-install-libfaac-dev), [CentOS instructions](http://pkgs.org/centos-6-rhel-6/linuxtech-x86_64/libfaac-devel-1.28-3.el6.x86_64.rpm.html)
     1. ffmpeg (from source)
1. You will not need libopus
1. Use normal user privileges when compiling from source except for the final step for each library - i.e. log in as a regular user for all the `./configure` and `make` commands, but use either `sudo make install` (if your user has sudo privileges) or `su -c 'make install'` when installing the libraries
1. The audio codec libraries, libfdk_aac and libfaac, are not currently compatible with the GPL. In order to incorporate them into your ffmpeg build, you need to enable the nonfree configure option. See the [details on the ffmpeg site](http://ffmpeg.org/trac/ffmpeg/wiki/AACEncodingGuide) for further information.  
1. Use the following instead of the configure line included in the compiliation guides
```
./configure --enable-gpl --enable-nonfree --enable-libfdk_aac --enable-libmp3lame --enable-libtheora --enable-libvorbis --enable-libvpx --enable-libx264 --enable-libfaac
```
1. If the line above does not work, you may need some extra flags to compile ffmpeg successfully - try this instead
```
./configure --prefix="$HOME/ffmpeg_build" --extra-cflags="-I$HOME/ffmpeg_build/include" --extra-ldflags="-L$HOME/ffmpeg_build/lib" --bindir="$HOME/bin" --extra-libs="-ldl" --enable-gpl --enable-nonfree --enable-libfdk_aac --enable-libmp3lame --enable-libtheora --enable-libvorbis --enable-libvpx --enable-libx264 --enable-libfaac
```
1. If you get the following error when configuring ffmpeg  
`ERROR: libx264 not found`  
    1. Double-check that you ran the x264 section with the following configure line `./configure --enable-static --disable-opencl`
    1. Try running `cd ~/ffmpeg-sources/x264 | sudo ldconfig`
    1. Try re-running the x264 section with the following configure line `./configure --enable-static --prefix=/usr`  
1. Be sure to add all the libraries to your path with `sudo ldconfig` after you've installed ffmpeg itself
1. Confirm ffmpeg by copying a video onto the system, then executing  
`ffmpeg  -itsoffset -4  -i videofile.name -vcodec mjpeg -vframes 1 -an -f rawvideo -s 320x240 test.jpg`  
and you should get a usable jpg file called test.jpg as a result

[1]: http://cumulusclips.org/docs/install-ffmpeg-x264-on-centos/  "Alternate CentOS installation instructions"

# Verification/Validation Steps

# Next Step
Proceed to [Install fits](https://github.com/curationexperts/hydradam/wiki/Installation%3A-fits) or return to the [Overview](https://github.com/curationexperts/hydradam/wiki/Production-Installation:-Overview) page.