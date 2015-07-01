##### Post Installation of Ubilinux

* load ubilinux  
* change root password  
* change hostname  
* change locale,timezone, check date/time  
```
  # dpkg-reconfigure tzdata
  # dpkg-reconfigure locales
```
* add connectivity, wifi  

###### Contents of /etc/network/interface for roaming
```
    auto lo
    iface lo inet loopback

    # interfaces(5) file used by ifup(8) and ifdown(8)
    auto lo
    iface lo inet loopback

    #auto usb0
    iface usb0 inet static
        address 192.168.8.15
        netmask 255.255.255.0
    
    allow-hotplug wlan0
    iface wlan0 inet manual
        wpa-roam /etc/wpa_supplicant/wpa_supplicant.conf
    
    iface default inet dhcp

    #iface home inet dhcp
    #iface xpc-office inet dhcp
    #iface hackerspace inet dhcp
    #iface adnan-mobile inet dhcp
```
###### Contents of /etc/wpa_supplicant/wpa_supplicant.conf for roaming
```
    # http://www.debuntu.org/how-to-wifi-roaming-with-wpa-supplicant/

    ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
    update_config=1

    network={
        id_str="home"
        ssid="LeglessSpider"
        psk="TheXfiles"
    }

    network={
        id_str="xpc-office"
        ssid="hf-work-space"
        psk="1234567890"
    }

    network={
        id_str="hackerspace"
        ssid="hackerspace.5G"
        psk="0xta1l50up"
    }
```

* apt-get update, upgrade  
* add "IPQoS 0x00" into /etc/ssh/ssh_config, /etc/ssh/sshd_config  
* install sudo, build-essentials, git, etc  
* add user, me. update .bashrc, .bash_aliases  
* move /usr/share to /home/share, and relink (to free up partition 1).  
```
  # cd /usr  
  # cp -rp share /home  
  # mv share share.orig  
  # ln -sf /home/share  
  [reboot and check]  
  # cd /usr  
  # rm -rf share.orig [Ulp!]  
```
* add and mount external SDcard  
```
  # nano add /etc/fstab with
    /dev/mmcblk1p1  /mnt/extp1      auto    defaults                        1  1
    /dev/mmcblk1p2  /mnt/extp2      auto    defaults                        1  1
    /dev/mmcblk1p3  /mnt/extp3      auto    defaults                        1  1
  # mount /mnt/extp2
  # mkdir /mnt/extp2/home/username
  # ln -sf /mnt/extp2/home/username /home/username/sdcard
```

* install i2c-tools
```
  # apt-get install i2c-tools
  # usermod -aG i2c username
```
* make install libmraa, upm  
* test videodev  

* test audio stuff  

##### Installing mjpg-streamer
```
apt-get install subversion libv4l-dev libjpeg8-dev imagemagick v4l-utils
make USE_LIBV4L2=true clean all
sudo make install
```
add to /etc/rc.local
```
/usr/local/bin/mjpg_streamer -i "/usr/local/lib/input_uvc.so -n -r 320x240 -f 15" -o "/usr/local/lib//output_http.so -n -p 8081 -w /usr/local/www" &
```
Reference:  
https://github.com/meinside/rpi-mjpg-streamer  
https://gist.github.com/foosel/8185988  

##### Building OpenCV-3.0 with Intel IPP and TBB enabled
https://software.intel.com/en-us/articles/opencv-300-beta-ipp-tbb-enabled-on-yocto-with-intel-edison  
https://help.ubuntu.com/community/OpenCV#Installation  

###### Current effort 2015-06-28
  # time cmake -D WITH_IPP=ON -D WITH_TBB=ON -D WITH_CUDA=OFF -D WITH_OPENCL=OFF -D BUILD_SHARED_LIBS=OFF -D BUILD_PERF_TESTS=OFF -D BUILD_TESTS=OFF .
  # make -j2
