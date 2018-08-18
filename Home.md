## Goal
![Schematic](https://raw.githubusercontent.com/samm-git/hvezdarna-camera/master/images/hvezdarna.png)
## Hardware
### Camera
<img width="200" height="165"  alt="Bresser Camera" src="https://raw.githubusercontent.com/samm-git/hvezdarna-camera/master/images/camera-bresser.jpg">


Could be connected using WiFi (proprietary Android application) or using MiniUSB socket (visible as UVC camera).

```
 USB VID/PID: 04d6:e102 Mentor Graphics UVC..  Serial: 12345
 Supported modes:
   160x120@[30.000030 30.000030]fps
   176x144@[30.00§0030 30.000030]fps
   320x240@[30.000030 30.000030]fps
   640x360@[30.000030 30.000030]fps
 Supported pixel formats:
   uyvy422
   yuyv422
   nv12
   0rgb
   bgr0
```
### PowerBank
Anything with 5V output should work. Probably good idea to have charge indication
### Computer
Should it be RPi3? Or we can take a look on some alternatives? What is a streaming capacity of the Quad-Core BCM2837B0 1.4 GHz? How long it will live on USB power supply?

### Requirements
Software should be able to:
- Capture input stream
- Display it on the connected monitor
- Stream to the internet?!?
- Stream to the local WIFI AP (subject to experiment)
- Stream to facebook or/and youtube? 
- Free and OpenSource