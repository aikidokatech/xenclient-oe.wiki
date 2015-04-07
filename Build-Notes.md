##Current Build Considerations  

* Please use binutils >= 2.24.  Otherwise the ghc libraries will generate assembler errors. (Error: expecting string instruction after `rep')
* There are still plenty of SELinux permissions/label issues.  You will need to run the images in permissive mode.  
* ~~GHC will fail to build with 4.9.2 (sid).  Might be the entire 4.9.x line. "error: frame pointer required, but reserved"~~ Fixed via patch    

##Branches  

* daisy-wip2: This was the initial start of the work.  Recipes are held back to the original versions when possible.  Includes the qemu 1.4 work.  
* daisy: Based on daisy-wip2, this branch is for moving all recipes to follow the upstream OE daisy release.  Most all work is here now.  Includes the qemu 1.4 work.  
* dizzy: Based on daisy-wip2, the branch is for moving all recipes to follow the upstream OE dizzy release.  A lot of work needs to be done due to build system changes in dizzy.  When an issue is resolved it will be pushed to daisy-wip2 and daisy will be rebased.  This needs to be rebased on the daisy branch instead.