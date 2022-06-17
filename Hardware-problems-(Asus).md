## On Asus 11th gen laptop, pre-installed Windows 10/11 boots without any passwords, but Drive Badger sees the drive as Bitlocker-encrypted

This is very similar to problem with post-2019 [HP laptops](Hardware-problems-(HP)), except you don't have to uninstall any McAfee software.

Also, Windows 11 Home in "S" mode delays synchronizing Bitlocker keys with Microsoft account - so if you can't find your recovery key [here](https://account.microsoft.com/devices/recoverykey), then the easiest method of getting it, is to print it, using "Microsoft Print to PDF" printer:

<img src="https://payload.pl/wp-content/uploads/2022/06/windows-11-print-recovery-key.png" width="550">


## I can't get into UEFI setup or Boot menu on Asus 11th gen laptop

Asus 11th generation laptops (eg. [Asus x415](https://www.asus.com/Laptops/For-Home/All-series/ASUS-X415/), or Asus ZenBook models made in 2020 or later) come with Fast boot option enabled by default. This prevents getting into boot menu.

#### Stage 1: disabling Fast boot in Windows

You need to log in to Windows, and go to Control panel:

<img src="https://www.partitionwizard.com/images/uploads/articles/2020/07/asus-boot-menu/asus-boot-menu-4.png" width="550">

#### Stage 2: disabling Fast Boot and Secure Boot Control in UEFI

Reboot your laptop, while pressing Esc during start. You will get into UEFI - from this point, you need to follow [this manual](https://www.asus.com/support/FAQ/1013017/) from point 3:

Press F7 to switch to Advanced mode:

<img src="https://payload.pl/wp-content/uploads/2022/06/asus-cd1113a8-c703-4628-805c-3cffb1307654.png" width="550">

Go to Boot tab and disable Fast Boot option:

<img src="https://payload.pl/wp-content/uploads/2022/06/asus-68292645-b92d-41eb-a234-12048d00f7a5.png" width="550">

Go to Security tab, find Secure Boot options group at the bottom, click it:

<img src="https://payload.pl/wp-content/uploads/2022/06/asus-2eab4bc0-b9f9-4a1a-b102-2ffd445c5516.png" width="550">

and disable Secure Boot Control option:

<img src="https://payload.pl/wp-content/uploads/2022/06/asus-6bff42c6-efdc-49e7-82d7-3f8fbcc01e51.png" width="550">

Now go to Save & Exit tab and confirm saving changes.


#### Stage 3: booting Drive Badger

Reboot your laptop, while pressing Esc during start. Now, in the startup screen, you can choose your Drive Badger USB drive and it should boot properly.

#### Stage 4: reverting changes

After you finished with data exfiltration, you need to revert your changes, at least these in UEFI - otherwise Windows won't start, and will show [Bitlocker](Encryption-support-(Bitlocker)) recovery screen.
