The PineTab2 is a cool little linux tablet from Pine64. It's not very powerful, so it might be a good candidate to run [Lomiri](https://gitlab.com/ubports/development/core/lomiri) desktop environment on my PineTab2. 

1. On another Linux box, download [archlinux-pinetab2-barebone](https://github.com/dreemurrs-embedded/Pine64-Arch/releases/download/20250728/archlinux-pinetab2-barebone-20250728.img.xz)
2. Unzip and flash to an SD card:

    1.`unxz -dv archlinux-pinetab2-barebone-20250728.img.xz`

    2.`dd bs=4M if=archlinux-pinetab2-barebone-20250728.img of=<DEV-TARGET> conv=fsync oflag=direct status=progress`
4. blah
