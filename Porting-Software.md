### Dalvik (libdex only) Notes
* Obtained libdex from https://github.com/android/platform_dalvik
* Pulled out libdex directory, and changed file extensions from .cpp, to .cc to make the Pistachio build system happy
* Moved C++ source files into a "dis" directory, temporarily
* Tried building sha1.cc, after updating syslaunch/Makefile:

``libdex/sha1.o: In function `SHA1Transform':``<br/>
``/home/tyson/pistachio/user/apps/syslaunch/libdex/sha1.cc:134: multiple definition of `environ'``<br/>
``syslaunch.o:/home/tyson/pistachio/user/apps/syslaunch/syslaunch.cc:35: first defined here``<br/>
``make: *** [syslaunch] Error 1``
* Temporarily disabled building syslaunch.cc:
``crt0-ia32.o: In function `_start':``
``/home/tyson/pistachio/user/apps/syslaunch/crt0-ia32.S:41: undefined reference to `main'``

It seems that there's a conflict in the definition of main():
```int main(void)```, vs ``int main(int argc, char** argv)`` - we can probably just rename their version
* Ended up moving sha1.cc into user/lib/io, so it gets built as part of the libc, without complaints...

Let's try Leb128.cc:

``In file included from libdex/Leb128.h:24:0,``

``                 from libdex/Leb128.cc:21:``

``libdex/DexFile.h:44:24: fatal error: cutils/log.h: No such file or directory``

`` #include "cutils/log.h"``

``                        ^``
