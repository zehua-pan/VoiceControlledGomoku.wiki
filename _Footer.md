# issues and solutions:
Issues:
1. empty FIFO content freezes the program.
Solution:
Send none empty content to the FIFO.

Issues:
2. compatibility on piTFT - connect RPi without HDMI cable does not start the program properly
Solution:
We set the initial FB channel to Fb0

Issues:
3. falsy speech recognition (similar pronunciation)
Solution:
We made a global map to create the key as words with similar pronunciation to the target words, the value will be the target word.

Issues:
