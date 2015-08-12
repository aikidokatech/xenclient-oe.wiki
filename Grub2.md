The grub2 git build from upstream seems to be able to handle all our grub work without any of our patches.  So far I have only tested this with new installs and not with upgrades.  Moving to grub2 also required a tweak to tboot's xenclient policy patch.  It appeared to change when move_modules was run (loader.c) with no explanation as to why.  For now I have removed that portion of the loader.c changes.  To test grub2 do the following:  
  
1. Clone https://github.com/aikidokatech/xenclient-oe.git and check out the grub2 branch.  (copying just the recipe from this branch into an existing xenclient-oe repo will not be enough)  
2. Set the preferred version for Grub in your build/conf/local.conf (see https://github.com/aikidokatech/openxt/commit/7731e270813bcb49627b93fa4f34a776196c9b80 as reference)  
3. Change the ext3 sizing in build/conf/local.conf (see https://github.com/aikidokatech/openxt/commit/90db8e429c465936202fccfa62c09a073ba0f392 as reference)  
  
What is still needed:  
* Rebase on kernel 3.18.  Currently have done so locally and testing the build process.
* People to test new installs and upgrades
* Porting of the branding and prevent editing patches
* Further cleaning of the install-bootloader script (a lot more can probably be removed)
* I currently install to /dev/sda, but I believe this is something we should probably be detecting first.
* When I originally tried the Grub2 2.00 recipe I was using ported versions of our patches and it failed to handle the blocklist installation.  It is possible it may have succeeded if I did not port our patches and needs to be tested one more time.