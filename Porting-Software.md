### Dalvik (libdex only) Notes
* Obtained libdex from https://github.com/android/platform_dalvik
* Pulled out libdex directory, and changed file extensions from .cpp, to .cc to make the Pistachio build system happy
* Moved C++ source files into a "dis" directory, temporarily
* Tried building sha1.cc, after updating syslaunch/Makefile:

``libdex/sha1.o: In function `SHA1Transform':``<br/>
``/home/tyson/pistachio/user/apps/syslaunch/libdex/sha1.cc:134: multiple definition of `environ'``<br/>
``syslaunch.o:/home/tyson/pistachio/user/apps/syslaunch/syslaunch.cc:35: first defined here``<br/>
``make: *** [syslaunch] Error 1``