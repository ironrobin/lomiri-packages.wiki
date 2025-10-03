My screen is broken so touch inputs are completely wonky. Until I get it fixed I can use this udev rule to turn off the touchscreen 

```
[alarm@danctnix rules.d]$ cat /etc/udev/rules.d/99-disable-goodix-ts.rules 
# Unbind Goodix touchscreen as soon as it appears
ACTION=="add", SUBSYSTEM=="i2c", DRIVER=="Goodix-TS", RUN+="/bin/sh -c 'echo -n %k > /sys/bus/i2c/drivers/Goodix-TS/unbind'"
```