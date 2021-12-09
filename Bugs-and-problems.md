# Bug about FIFO
## Description
there might be some history values left in FIFO
## reason
???
## solved 
remove FIFO and recreate it every time we want to receive commands from Gomoku or speech recognition module

# Bug about LED
## Description 
both LED glows
## solved
clean up GPIO

# Bug about output
## Description
multiple outputs of the terminal
## reason
multiple speech recognition running in the background at the same time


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

# Bug about jack control
## Description
when running the speech_recognition module, we got an error like
```
cannot connect to server, jack control...
```
## Sovled
don't use real time transition, instead, save the video and then handle it

# Bug about



