Make sure to also check out the build notes.  

1) Clone the openxt fork.  

    git clone https://github.com/aikidokatech/openxt.git  
2) Checkout the modern-oe branch before doing any other setup.  If going to try the "daisy" branch of xenclient-oe, checkout the "daisy" branch of openxt.

    git checkout modern-oe  
3) Copy example-config to .config and edit as needed (add certs)  

    cp example-config .config  
4) Run the oe setup step  

    ./do_build.sh -s setupoe  
5) Change to the xenclient-oe repo root  

    cd build/repos/xenclient-oe  
6) Checkout the daisy-wip2 branch.  Alternatively you can check out the "daisy" branch where I am working to follow as much of upstream OE as I can.  

    git checkout daisy-wip2  
7) Go back to the build directory  

    cd ../..  
8) Make sure INHIBIT_PACKAGE_STRIP is commented out in build/conf/local.conf.  

9) Patch gcc-cross-init to avoid a potential patching failure.  (Race condition?)  

    DISTRO="openxt" MACHINE="xenclient-dom0" ./bb -c patch gcc-cross-initial  
10) Go back to the openxt directory.  

    cd ..  
11) Build the images.  

    ./do_build.sh

Individual images and recipes can be built/cleaned from the openxt/build directory.  Examples below.

* Build the initramfs image  
  
    DISTRO="openxt" MACHINE="xenclient-dom0" ./bb xenclient-initramfs-image  
* Build the stubdomain initramfs image (GHC native libraries may fail but I think I fixed that)  
  
    DISTRO="openxt" MACHINE="xenclient-stubdomain" ./bb xenclient-stubdomain-initramfs-image
11) Build the dom0 image (will fail in rootfs finding initscripts-functions)  
  
    DISTRO="openxt" MACHINE="xenclient-dom0" ./bb xenclient-dom0-image  
* Build the ndvm image (xenclient-nws will fail finding libpthread)  
  
    DISTRO="openxt" MACHINE="xenclient-ndvm" ./bb xenclient-ndvm-image  