##Current Build Considerations  

* Please use binutils >= 2.24.  Otherwise the ghc libraries will generate assembler errors. (Error: expecting string instruction after `rep')
* There are still plenty of SELinux permissions/label issues.  You will need to run the images in permissive mode.  
* Running newrole in the ndvm causes a segmentation fault.  Therefore it is necessary to change the ndvm SELinux config to permissive before building.  
* GHC will fail to build with 4.9.2 (sid).  Might be the entire 4.9.x line. "error: frame pointer required, but reserved"  

##Branches  

* daisy-wip2: This is where the core of the work is being done.  Most issues will come here to die once a resolution is found.  Recipes are held back to the original versions when possible.  
* daisy: Based on daisy-wip2, this branch is for moving all recipes to follow the upstream OE daisy release.  When an issue is resolved it will be pushed to daisy-wip2 and daisy will be rebased.  
* dizzy: Based on daisy-wip2, the branch is for moving all recipes to follow the upstream OE dizzy release.  A lot of work needs to be done due to build system changes in dizzy.  When an issue is resolved it will be pushed to daisy-wip2 and daisy will be rebased.  