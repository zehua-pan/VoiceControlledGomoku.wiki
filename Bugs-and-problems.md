#  Bug about pyaudio
## Description
when installing pyaudio, we got error like this
```
       29 | #include "portaudio.h"
          |          ^~~~~~~~~~~~~
    compilation terminated.
    error: command 'x86_64-linux-gnu-gcc' failed with exit status 1
```
## Solved
### Links
https://stackoverflow.com/questions/48690984/portaudio-h-no-such-file-or-directory
### Summary
Use command
+ $ sudo apt install portaudio19-dev python3-pyaudio

 have another warning, but successfully install pyaduio
```
ERROR: Failed building wheel for pyaudio
```
In Ubuntu20.04 at this time, this module can be run correctly.




