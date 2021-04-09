## My MSI laptop/desktop doesn't show Drive Badger USB device in boot menu

Go to BIOS (UEFI) settings and see, if it detects your USB device. If not, check the device, cable etc.

This is a very common behavior for MSI hardware with Boot mode set to UEFI - unlike on most other hardware, MSI boot menu shows only UEFI-compatible devices (that passed some initial compatibility verification).

**Solution:** go to BIOS (UEFI) settings and change Boot mode to Legacy. Remember to change it back after finished attack.


## Drive Badger works very slow or doesn't start at all, being stuck at:

- `ISOLINUX 6.04` error on black screen
- lots of `uas_eb_abort_handler` errors during Linux kernel boot
- lots of other startup errors suggesting problems with storage

Particular MSI hardware, 