sometimes peripherals (mouse, keyboard) don't work after some time of inactivity. to fix, go to grub customizer and edit this:
```
GRUB_CMDLINE_LINUX_DEFAULT="usbcore.autosuspend=-1"
```
if you have previous settings, you can add this to that like:
```
GRUB_CMDLINE_LINUX_DEFAULT="dis_ucode_ldr usbcore.autosuspend=-1"
```