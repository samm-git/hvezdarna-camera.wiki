## Goal
![Schematic](https://raw.githubusercontent.com/samm-git/hvezdarna-camera/master/images/hvezdarna.png)
## Hardware
### Camera
![](https://raw.githubusercontent.com/samm-git/hvezdarna-camera/master/images/camera-bresser.jpg)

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

## Software
Software should be able to:
- Capture input stream
- Display it on the connected monitor
- Stream to the internet?!?
- Stream to the local WIFI AP (subject to experiment)
- Stream to facebook or/and youtube? 
- Free and OpenSource