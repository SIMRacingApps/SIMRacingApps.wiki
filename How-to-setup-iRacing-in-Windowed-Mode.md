iRacing can be configured to run in Windowed Mode and still be full screen.

To do this, in your Documents\iRacing\app.ini file, set the following variables. Please keep a backup copy of this file before you change it for reference. This example is for 1 monitor.

_**Note: Only edit this file when iRacing is not running. Otherwise, when it exits, it will overwrite your changes to what they were when it first launched.**_

# Documents\iRacing\app.ini
```
[Graphics DX11]
fullScreen=0                   ;0=windowed mode, 1=full screen mode (other variables are not used in full screen mode)
border=0                       ;0=no borders or header, 1=header visible.
reduceFramerateWhenFocusLost=0 ;Set to zero so iRacing will not slow down while clicking an App
windowedMaximized=1            ;if borders are off, this is the only way to get to maximize.
windowedXPos=0                 ;locate the window on the display you want it maximized on.
windowedYPos=0                 ;locate the window on the display you want it maximized on.
windowedWidth=1920             ;optional, will only be used if not maximized. Set to your dimension.
windowedHeight=1080            ;optional, will only be used if not maximized. Set to your dimension.
[Audio]
muteWhenFocusLost=0            ;set this to 0 to hear sim sounds when another program has the keyboard focus
```

# Triple Screens
Probably the only thing you will change from above is the following

```
[Graphics DX11]
windowedWidth=5760             ;optional, will only be used if not maximized. Set to your dimension.
deviceIdx=0                    ;which adapter. Depends on how many monitors you have. If 0 doesn't work, try 1.
                               ;This is also used in fullscreen mode, so you probably do not have to change it.
```