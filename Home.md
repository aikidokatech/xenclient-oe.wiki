Make sure to also check out the build notes.  

1) Clone the openxt fork.  

    git clone https://github.com/aikidokatech/openxt.git  
2) Checkout the fido branch before doing any other setup.  I do not have a jethro branch here as not changes have yet been needed for jethro.  

    git checkout fido  
3) Copy example-config to .config and edit as needed (add certs).  This includes entering the correct branch to check out.  OE_BRANCH should be either fido or jethro.  Bitbake version should match what is listed in the build status page on the wiki.  I have pre-populated the correct hash for meta-java.  This is the last commit that actually contained icedtea6 and openjdk6.   

    cp example-config .config  
4) Run the oe setup step  

    ./do_build.sh -s setupoe  
5) Go back to the openxt directory.  

    cd ..  
6) Build the images. Remember to alter the steps in the script or specify them with -s.  

    ./do_build.sh

Individual images and recipes can be built/cleaned from the openxt/build directory.  Examples below.

* Build the initramfs image  
  
    DISTRO="openxt" MACHINE="xenclient-dom0" ./bb xenclient-initramfs-image  
* Build the stubdomain initramfs image (GHC native libraries may fail but I think I fixed that)  
  
    DISTRO="openxt" MACHINE="xenclient-stubdomain" ./bb xenclient-stubdomain-initramfs-image
* Build the dom0 image (will fail in rootfs finding initscripts-functions)  
  
    DISTRO="openxt" MACHINE="xenclient-dom0" ./bb xenclient-dom0-image  
* Build the ndvm image (xenclient-nws will fail finding libpthread)  
  
    DISTRO="openxt" MACHINE="xenclient-ndvm" ./bb xenclient-ndvm-image  