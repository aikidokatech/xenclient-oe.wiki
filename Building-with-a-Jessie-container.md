These instructions will give you a container capable of building the jethro based OpenXT repo.  
  
1) Install debootstrap from AUR (Arch specific step).  The method will vary on if you use yaourt or have added the repo for use with pacman.  

    yaourt debootstrap  
2) Download the Debian Jessie rootfs.  

    sudo debootstrap --arch=i386 jessie ./jessie-i386-01  
3) Start the container.  

    sudo systemd-nspawn --personality=x86 -D ./jessie-i386-01/  
4) Update apt.  

    apt-get update  
5) Install OE dependencies.  

    apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib build-essential chrpath socat libsdl1.2-dev xterm  
6) Install additional OpenXT dependencies.  

    apt-get install vim sed wget cvs subversion coreutils texi2html docbook-utils python-pysqlite2 help2man desktop-file-utils cpio sudo rpm curl ghc guilt iasl quilt bin86 bcc liburi-perl genisoimage policycoreutils  
7) Create a build user.  

    adduser build  
    cd ~  
8) Skip to step 9 if not sharing any directories from outside the container or if you bound them already in step 3.  If you intend to bind the directories within the build user's home directory, you need to wait until it was created in step 7 to bind.  The directory will be bound to the exact same path.  Exit the container and restart it, binding any existing directories to use within the container, i.e. OE download cache.  Hit CTRL-[ three times to exit container and then restart it, binding the directories.

    sudo systemd-nspawn --bind=/<path-to-oe-download-cache> --personality=x86 -D ./jessie-i386-01/  
9) Become the build user.  

    su build  
10)  Clone the OpenXT repo.  

    git clone https://github.com/OpenXT/openxt.git  
11) 
    

