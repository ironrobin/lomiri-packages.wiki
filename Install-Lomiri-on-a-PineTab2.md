The PineTab2 is a cool little linux tablet from Pine64. Since Lomiri is a lightweight DE intended for mobile linux, this might be a good candidate to run [Lomiri](https://gitlab.com/ubports/development/core/lomiri) on my PineTab2. 

1. On another Linux box, download [archlinux-pinetab2-barebone](https://github.com/dreemurrs-embedded/Pine64-Arch/releases/download/20250728/archlinux-pinetab2-barebone-20250728.img.xz)
2. Unzip and flash to an SD card:
    1. `unxz -dv archlinux-pinetab2-barebone-20250728.img.xz`
    2. `dd bs=4M if=archlinux-pinetab2-barebone-20250728.img of=<DEV-TARGET> conv=fsync oflag=direct status=progress`
3. Put the SD card into your PineTab2 and boot it up
4. Now you should have a danctnix shell. `ip a` should should a wireless adapter
5. Connect to the internet:
    1. `nmtui`
7. In pacman.conf:
    1. uncomment line: `#ParallelDownloads = 5` -> `ParallelDownloads = 4`
    2. add my repo
    ```
    [ironrobin-lomiri]
    Server = https://github.com/ironrobin/lomiri-packages/releases/download/packages
    ```
8. Trust my gpg key:
```
sudo pacman-key --recv-keys 6ED02751500A833A
sudo pacman-key --lsign-key 6ED02751500A833A
```
9. Sync repos `sudo pacman -Sy`
10. We need a DM, install LightDM:
    1. `sudo pacman -S --needed lightdm lightdm-gtk-greeter xorg-server xorg-xrandr mesa`
    2. `sudo systemctl enable lightdm`

11. In `/etc/lightdm/lightdm.conf:`
```
[Seat:*]
greeter-session=lightdm-gtk-greeter
greeter-setup-script=/usr/local/bin/greeter-setup.sh
```
In `/usr/local/bin/greeter-setup.sh`
```
#!/bin/sh
# Minimal LightDM greeter setup: rotate screen

# Use the greeter's X session
export DISPLAY=${DISPLAY:-:0}
export XAUTHORITY=${XAUTHORITY:-/run/lightdm/root/:0}

# Rotate the primary/first connected output to landscape (right)
OUT="$(xrandr --query | awk '/ connected primary/{print $1; exit} / connected/{print $1; exit}')"
[ -n "$OUT" ] && xrandr --output "$OUT" --rotate right || true

exit 0
```
12. Install Lomiri
`sudo pacman -S --needed lomiri lomiri-session lomiri-wallpapers iio-sensor-proxy`
13. Install indicators
`sudo pacman -S --needed lomiri-indicator-network ayatana-indicator-bluetooth ayatana-indicator-datetime ayatana-indicator-display ayatana-indicator-power ayatana-indicator-session ayatana-indicator-sound libayatana-common repowerd`
14. Enable Indicators
`systemctl --user enable --now lomiri-indicator-network ayatana-indicator-bluetooth lomiri-indicator-datetime ayatana-indicator-messages ayatana-indicator-display ayatana-indicator-power ayatana-indicator-session ayatana-indicator-sound`
`sudo systemctl enable --now repowerd`

Enjoy!

