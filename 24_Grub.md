## Fix: sometimes not booting correctly
- `sudo nano /etc/default/grub`
- change this line as: `GRUB_CMDLINE_LINUX_DEFAULT="dis_ucode_ldr"`
- run `update-grub`
- reboot