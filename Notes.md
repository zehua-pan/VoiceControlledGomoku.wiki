# Useful commands
## Command to check peripheral devices of Linux
$ lsusb
$ 
## 


# Test USB microphone on Linux
## Links
https://linuxconfig.org/how-to-test-microphone-on-ubuntu-20-04-focal-fossa
## Summary steps
Use commands
+ $ sudo arecord -l
+ $ sudo arecord -f S16_LE -d 10 -r 16000 --device="hw:1,0" /tmp/test-mic.wav





## 