###### command line with alsa ######
```
pocketsphinx_continuous -samprate 16000/8000/48000 -adcdev plughw:1,0 -inmic yes -lm 8877.lm -dict 8877.dic
```
.  
###### command line with pulseaudio ######
```
pocketsphinx_continuous -samprate 16000/8000/48000 -adcdev 9 -inmic yes -lm 8877.lm -dict 8877.dic
```