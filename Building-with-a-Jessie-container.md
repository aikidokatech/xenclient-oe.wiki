These instructions will give you a container capable of building the jethro based OpenXT repo.  
  
1) Install debootstrap from AUR (Arch specific step).  The method will vary on if you use yaourt or have added the repo for use with pacman.  

    yaourt debootstrap  
2) Download the Debian Jessie rootfs.  

    sudo debootstrap --arch=i386 jessie ./jessie-i386-01  
3) Start the container.  

    sudo systemd-nspawn --personality=x86 -D ./jessie-i386-01/  
4) Update the container.  

    apt-get update  
    apt-get upgrade  
5) Install OE dependencies.  

