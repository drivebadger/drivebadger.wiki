# TL;DR so how long the attack will take?

On fast computer, using one of [recommended external SSD drives](Recommended-hardware), connected to USB 3.0 port, with the amount of data typical for CEO/COO/CFO, HR/payroll specialist or average office worker, **the whole attack phase should take below 2 minutes**.

But on [slow computer](LUKS-performance), and with the amount of data typical to software developer, graphics designer, CAD designer etc., it can take even over 1 hour.


# Overview

This page explains, how to calculate the rough time required for attack on the given computer, based on more or less detailed assumptions.

As you could expect, attack speed depends mainly on computer CPU performance and external SSD drive write performance. But when you look at the details, these is a second most important factor: attack operator. And his/her reaction speed.


## Before the actual attack starts

When you run the data exfiltration attack (using either Drive Badger or any other tool/ad-hoc script), there are several phases - it important to be aware, that **each phase can stuck and stop the attack**.


Phase | Waits for
:--- | ---
Shutting down the installed operating system | Windows shuts down services automatically, and asks userspace programs, eg. Outlook, to close itself - now, if you [configured Outlook to purge Deleted items on close](https://superuser.com/questions/573703/how-to-have-outlook-emptying-trash-on-quit-without-asking), it will try to show question dialog (invisible to user at this point), and wait until Windows forces it to close. This can delay the restart usually by 2 minutes.
ACPI computer restart | Usually happens without any problems, but [sometimes ACPI fails](Hardware-problems-(universal)#my-computer-stops-indefinitely-just-before-shutdownreboot) - just be ready to manually push Power button.
BIOS/UEFI start, internal tests, starting additional firmware (gigabit ethernet, RAID controller, graphics card, server management card etc.) | 
Detecting RAID/storage configuration | 
Detecting DHCP servers / PXE boot by network interface | This can take up to several minutes, if LAN cable is connected, and no DHCP server responds (despite of the reason). Usually you can skip that by pressing Esc, when you see messages about DHCP/PXE.
Entering boot menu | Shows only if you pressed F9/F11/F12/F10/F8/F2/Del key during previous phases (except [Lenovo](Hardware-problems-(Lenovo)), where it is different).
Boot menu | Shows devices available to boot from. If you don't see your Drive Badger device here, first try to use different USB port (on [MSI](Hardware-problems-(MSI))), then go to BIOS/UEFI settings and disable Boot mode to Legacy.
MBR and loading GRUB menu | You should see the blue graphical Kali Linux screen with a list of boot modes. Sometimes you can get a [black screen](Hardware-problems-(universal)#kali-linux-shows-black-screen-instead-of-booting), or text screen with just 1 line starting from `SYSLINUX`. Try changing graphics related settings in BIOS/UEFI.
GRUB menu | The [blue menu screen](How-to-start%3F) will wait indefinitely for your action - you need to choose Live USB Encrypted Persistence. | 
Configuring initial graphics mode, loading kernel and initrd, booting kernel | After you choose any option, depending on hardware type, either screen will go back to text mode, or a black frame will be opened on top of blue screen. On many [Dell](Hardware-problems-(Dell)) computers, the black frame hangs and your only option is to use Power button.
Waiting for password for LUKS-encrypted persistent partition | As above, you can be asked on top of Kali Linux dragon logo, or in text console. Both ways, it will wait indefinitely for user to enter the password.
[PBKDF2](https://en.wikipedia.org/wiki/PBKDF2) is calculated on given password | Depending on [chosen hash algorithm, number of iterations](Installing) and CPU performance, this can take from single seconds to even a few minutes.
Opening [LUKS persistent partition](LUKS-performance) | It given password was invalid, skip to "Waiting for password" phase.
Loading systemd, Kali Linux initial configuration | 
Starting system services, including detecting hardware by systemd+udevd, system-level DHCP client and Drive Badger (in background-waiting mode) | 
Starting physical console | Since now, you can use the console to run some disguise, or to show system processes and follow the attack.
Drive Badger waits 15 seconds in the background | Wait for possible DHCP network configuration.
Drive Badger waits another 20 seconds if `Xorg` was started in the meantime (either automatically, or by user) | Let's give the graphical interface additional 20 seconds to load everything smoothly.
Drive Badger starts processing partition UUID list (**the actual attack begins**) | 
Attack finishes, when last related task finishes (there is nothing waiting and notifying, you have to check manually) | Physical console still works, you can shutdown the computer or continue working on Kali Linux.


## Attack performance factors


- Drive Badger starts processing partition UUID list (the actual attack begins) - for each partition:
    - for encrypted partitions, each configured key/password is checked
    - it is mounted, passed through hook scripts, and rsync-ed using 340+ exclude rules
    - rsync works synchronically (partition by partition), but hooks can create additional background tasks




The general performance of the attack itself depends on:

- fast vs slow computer (in general)
- [USB 3.0 vs 2.0 port](Hardware-problems-(universal))
- [external SSD drive vs slower pen drive](Recommended-hardware)
- amount of local data to exfiltrate
- are there any network shares available to exfiltrate?



# Basic conditions





### work in progress

It depends on:



# Stages

- BIOS/UEFI start, internal tests, starting additional firmware (gigabit ethernet, RAID controller, graphics card, sound card, server management interfaces etc.)
- detecting RAID/storage configuration
- detecting DHCP servers / PXE boot by network interface
- MBR and loading GRUB menu
- GRUB - waiting for user decision
- configuring initial graphics mode, loading kernel and initrd, booting kernel
- waiting for password for LUKS-encrypted persistent partition
- PBKDF2(password)
- opening LUKS drive (on failure skip to waiting for password)
- loading systemd
- starting services, including detecting hardware by systemd+udevd, system-level DHCP client and Drive Badger (in background-waiting mode)
- starting physical console
- Drive Badger waits 15 seconds in the background + another 20 if Xorg is running until then
- Drive Badger starts processing partition UUID list (the actual attack begins) - for each partition:
    - for encrypted partitions, each configured key/password is checked
    - it is mounted, passed through hook scripts, and rsync-ed using 340+ exclude rules
    - rsync works synchronically (partition by partition), but hooks can create additional background tasks
- attack finishes, when last related task finishes (there is nothing waiting and notifying, user has to check himself)
- physical console still works, user can shutdown the computer or continue working on Kali Linux
