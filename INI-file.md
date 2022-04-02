# INI-file Configuration

Manage your virtual desktop backgrounds with this ini-file, which gets created automatically in the same directory as the executable.  I haven't built config management into the UI and probably won't, because it's simple enough to edit this ini-file by hand.

Let's walk through this example, which has been slightly modified after creation.

```
[VD0]
wallpaperStyle=10
tileWallpaper=0
wallpaper=C:\Users\dev1\Pictures\8292275241022d49089ec6d746504d6f (1).gif

[Help]
wallpaperStyles=Stretched:2, Centered:0, Tiled:0, Fill:10, Fit:6
tileWallpaper=Tiled:1, Not Tiled:0

[Application]
fileVersion=1.0.6555.38157
balloonTips=No

[VD1]
wallpaperStyle=10
tileWallpaper=0
wallpaper=file:///C:/Users/dev1/Pictures/vlcsnap-error138.png
desktopName=Main
[VD2]
wallpaperStyle=10
tileWallpaper=0
wallpaper=file:///C:/Users/dev1/Pictures/tumblr_static_retro-gaming-wallpapers-hdretro-gaming-wallpaper-anyone-b5012k7c.jpg
desktopName=Gaming
[VD3]
wallpaperStyle=10
tileWallpaper=0
wallpaper=file:///C:/Users/dev1/Pictures/8292275241022d49089ec6d746504d6f (1).gif
[VD4]
wallpaperStyle=10
tileWallpaper=0
wallpaper=file:///C:/Users/dev1/Pictures/8292275241022d49089ec6d746504d6f (1).gif
[VD5]
wallpaperStyle=10
tileWallpaper=0
wallpaper=file:///C:/Users/dev1/Pictures/8292275241022d49089ec6d746504d6f (1).gif
[VD6]
wallpaperStyle=10
tileWallpaper=0
wallpaper=file:///C:/Users/dev1/Pictures/8292275241022d49089ec6d746504d6f (1).gif
[VD7]
wallpaperStyle=10
tileWallpaper=0
wallpaper=file:///C:/Users/dev1/Pictures/8292275241022d49089ec6d746504d6f (1).gif
[VD8]
wallpaperStyle=10
tileWallpaper=0
wallpaper=file:///C:/Users/dev1/Pictures/8292275241022d49089ec6d746504d6f (1).gif
[VD9]
wallpaperStyle=10
tileWallpaper=0
wallpaper=file:///C:/Users/dev1/Pictures/8292275241022d49089ec6d746504d6f (1).gif
```
## [VD0]
This section records your original desktop background image and settings.  These settings get restored when you exit the program.

**Do not alter the values in this section**.
## [Help]
A cheat-sheet with values to use when setting the wallpaper style and tiling.
## [Application]
This section records the program version used to create the ini-file.

Here, you can control displaying balloon-tip notifications when changing desktops.  To disable balloon notifications, set the value 'balloonTips=No'.  You can also use 'false' or '0'.
## [VD1-9]
This is where you can modify any of these sections for each virtual desktop.

You can add a desktop name to any VD section, which will display in the tooltip and notification, e.g.

desktopName=Gaming

Upon ini-file creation, all desktops inherit the background settings from the original desktop.  In this example, desktops 1 and 2 have customized backgrounds and custom names.

Note that the wallpaper value is in URI format, not a typical Windows file path.  This means you can directly fetch images from the internet to display on your virtual desktops.  For example, you could use the value "https://i.kinja-img.com/gawker-media/image/upload/s--SGy28oLt--/c_scale,fl_progressive,q_80,w_800/lckyh1rlvnz5b8zxgype.jpg".  However, if you simply want to display an image from your harddrive, use the "file:///" prefix as shown in the default settings.

When switching virtual desktops, a copy of the new background image gets stored in your Temp folder.  No original images get altered in any way.
