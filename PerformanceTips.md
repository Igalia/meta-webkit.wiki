# Introduction

This section lists several tips that can improve the performance of [[WPE]] or [[WebKitGTK]] on your hardware.

## Enabling accelerated 2d canvas

Both WebKitGTK and WPE have a build option named `2dcanvas` on its packageconfig (which is disabled by default).
If enabled it will use the hardware GPU to accelerate the canvas. To enable it its also needed to enable the gl support on cairo. Example of how to enable it
* Set on `conf/local.conf`
   ```
   PACKAGECONFIG_append_pn-cairo = " glesv2 egl"
   PACKAGECONFIG_append_pn-wpewebkit = " 2dcanvas"
   ```
  * Note: This only is useful if your app uses HTML5 canvas. And the performance varies greatly depending on the hardware and OpenGL drivers in use.

## Enabling accelerated video decoding (gstreamer-gl)

Both WebKitGTK and WPE have a build option named `gst_gl` on its packageconfig (which is enabled by default).
If enabled it will enable decoding of videos inside the engine directly to an opengl surface, which allows for zero-copy composition. In order to also leverage hardware accelerated video decoding a gstreamer plugin supporting the platform has to be included on the image. Check for example how this can be done on the guides for the [[RPi]] or [[i.MX6]]

## Tunning Weston repaint-window

On some hardware and with some of backends that run over a wayland session, it may happen that the weston default  repaint window interval (7ms) is too low for WPE. That causes that WPE sometimes fails to deliver the frame in time for the vsync, causing a low frame-rate.

To see if you are affected by this, you can open [this simple benchmark of ```requestAnimationFrame()```](https://people.igalia.com/clopez/wkbug/fps-counter/raf_onload.html ) with WPE and check the value you get on your board: 


* If you are getting a value lower than 60FPS, then an idea is try to modify the weston repaint-window value.
To do that edit your weston.ini file (typically in `/etc/weston.ini`) and add something like this
  ```
  [core]
  repaint-window=15
  ```
* After that, restart weston (or reboot the board).

The value is in milliseconds. The best value should be something between 7 and 1000/60. Try with different values to check which one works better on your board.
