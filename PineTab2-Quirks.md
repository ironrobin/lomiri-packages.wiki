My screen is broken so touch inputs are completely wonky. Until I get it fixed I can use this udev rule to turn off the touchscreen 

```
[alarm@danctnix rules.d]$ cat /etc/udev/rules.d/99-disable-goodix-ts.rules 
# Unbind Goodix touchscreen as soon as it appears
ACTION=="add", SUBSYSTEM=="i2c", DRIVER=="Goodix-TS", RUN+="/bin/sh -c 'echo -n %k > /sys/bus/i2c/drivers/Goodix-TS/unbind'"
```

Switch normal and right-up orientations for the accelerometer in udev
```
[alarm@danctnix ~]$ cat /etc/udev/rules.d/61-sensor-mount-matrix.rules 
SUBSYSTEM=="iio", ENV{OF_COMPATIBLE_0}=="silan,sc7a20", ENV{ACCEL_MOUNT_MATRIX}:="1,0,0;0,0,1;0,-1,0"
```

Disable makepkg compression (PineTab2 slow)
in /etc/pacman.conf:
```
#PKGEXT='.pkg.tar.xz'
#SRCEXT='.src.tar.gz'
PKGEXT='.pkg.tar'
SRCEXT='.src.tar'
```
Enable wayland for electron apps (e.g., VS Code)
```
[alex@archlinux ~]$ cat ~/.config/environment.d/30-electron-ozone-wayland.conf
ELECTRON_OZONE_PLATFORM_HINT=auto
```