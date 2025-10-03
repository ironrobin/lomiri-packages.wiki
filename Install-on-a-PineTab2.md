The PineTab2 is a cool little linux tablet from Pine64. It's not very powerful, so it might be a good candidate to run [Lomiri](https://gitlab.com/ubports/development/core/lomiri) desktop environment on my PineTab2. 

1. On another Linux box, download [archlinux-pinetab2-barebone](https://github.com/dreemurrs-embedded/Pine64-Arch/releases/download/20250728/archlinux-pinetab2-barebone-20250728.img.xz)
2. Unzip and flash to an SD card:
    1. `unxz -dv archlinux-pinetab2-barebone-20250728.img.xz`
    2. `dd bs=4M if=archlinux-pinetab2-barebone-20250728.img of=<DEV-TARGET> conv=fsync oflag=direct status=progress`
3. Put the SD card into your PineTab2 and boot it up
4. Now you should have a danctnix shell. `ip a` should should a wireless adapter
5. Connect to the internet:
    1. `nmtui`
7. In pacman.conf:
    1. uncomment line: `#ParallelDownloads = 5` -> `ParallelDownloads = 5`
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
9. Sync repos `pacman -Sy`
10. We need a DM, install LightDM:
    1. `sudo pacman -S --needed lightdm lightdm-gtk-greeter xorg-server xorg-xrandr mesa`
    1. `sudo systemctl enable lightdm`

