###### command line with alsa ######
```
pocketsphinx_continuous -samprate 16000/8000/48000 -adcdev plughw:1,0 -inmic yes -lm 8877.lm -dict 8877.dic
```
The plughw:1,0 comes from by running the command below. Where 1=_cardnumber_, and 0=_subdevice_ of the card.

```
 arecord -l
**** List of CAPTURE Hardware Devices ****
card 0: Loopback [Loopback], device 0: Loopback PCM [Loopback PCM]
  Subdevices: 8/8
  Subdevice #0: subdevice #0
  Subdevice #1: subdevice #1
  Subdevice #2: subdevice #2
  Subdevice #3: subdevice #3
  Subdevice #4: subdevice #4
  Subdevice #5: subdevice #5
  Subdevice #6: subdevice #6
  Subdevice #7: subdevice #7
card 0: Loopback [Loopback], device 1: Loopback PCM [Loopback PCM]
  Subdevices: 8/8
  Subdevice #0: subdevice #0
  Subdevice #1: subdevice #1
  Subdevice #2: subdevice #2
  Subdevice #3: subdevice #3
  Subdevice #4: subdevice #4
  Subdevice #5: subdevice #5
  Subdevice #6: subdevice #6
  Subdevice #7: subdevice #7
card 1: U0x46d0x991 [USB Device 0x46d:0x991], device 0: USB Audio [USB Audio]
  Subdevices: 1/1
  Subdevice #0: subdevice #0
```
.  
###### command line with pulseaudio ######
```
pocketsphinx_continuous -samprate 16000/8000/48000 -adcdev 9 -inmic yes -lm 8877.lm -dict 8877.dic
```
The adcdev=9 comes from the pulseaudio _source_, which can be found by running the command
```
pactl list | grep -A3 Source
```