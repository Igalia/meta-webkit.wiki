## Tunning Weston repaint-window

On some hardware and with some of backends that run over a wayland session, it may happen that the weston default  repaint window interval (7ms) is too low for WPE. That causes that WPE sometimes fails to deliver the frame in time for the vsync, causing a low frame-rate.

To see if you are affected by this, you can open this page with WPE that is a simple benchmark of ```requestAnimationFrame()``` and check the value you get on your board: https://people.igalia.com/clopez/wkbug/fps-counter/raf_onload.html 


* If you are getting a value lower than 60FPS, then an idea is try to modify the weston repaint-window value.
To do that edit your weston.ini file (typically in `/etc/weston.ini`) and add something like this
  ```
  [core]
  repaint-window=15
  ```
* After that, estart weston (or reboot the board).

The value is in milliseconds. The best value should be something between 7 and 1000/60. Try with different values to check which one works better on your board.
