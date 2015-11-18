NOTE: Updating the build system does not enable the use of a 64-bit build system.  The machines/container still needs to be 32-bit until we can cross compile using the latest GHC or Haskell is no longer needed.  OCAML is also a limiting factor.  
  
The build system for the currently maintained branches is as follows:  
* Debian SID 32-bit systemd container  
* GCC 4.9.2  
* binutils 2.25  
* build host/container requires ntp to be installed (prevents "chown: invalid user: `ntp:ntp'")  
  
###jethro branch  
* builds and installs  
* bitbake 1.28  
* needs SELinux tweaked  
* using upstream pseudo so the ntp issue may not exist anymore  

###fido branch  
* builds and installs 
* bitbake 1.26 (bitbake 1.28 will throw errors) 
* needs SELinux tweaked  
* can't seem to go upstream with pseudo as refpolicy-mcs will fail during setfiles  

###dizzy branch  
* no longer maintained  

###daisy branch  
* no longer maintained  

###daisy-wip2 branch  
* no longer maintained  



