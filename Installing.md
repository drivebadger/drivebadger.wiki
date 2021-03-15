# First stage - installing Kali Linux

1. Download Kali Linux Live from [here](https://www.kali.org/downloads/). You can choose:

- 32-bit version - this version can be run on both 32-bit, and most 64-bit computers, so it is more universal (however since 2020, with each month there are more and more new UEFI-based computers and servers, that can't boot 32-bit images - eg. Dell PowerEdge T-series models made at least since 2020)
- 64-bit version - this version will run on any 64-bit computer or server, including the newest ones, but won't run at all on 32-bit hardware

 32-bit image (it is particularly tested with this version: https://cdimage.kali.org/kali-2020.1b/kali-linux-2020.1b-live-i386.iso) - in most cases, 32-bit is better than 64-bit, since
it can run anywhere, while 64-bit doesn't give you any additional advantages.

2. Write downloaded image to your chosen USB device (at least 8GB required just for testing, but 240GB-2TB recommended for field usage).

3. Create the third partition on that USB device (optionally with LUKS encryption, and optionally splitting it into 3rd and 4th partitions). See manuals https://www.kali.org/docs/usb/kali-linux-live-usb-persisten
ce/ and https://www.kali.org/docs/usb/dojo-kali-linux-usb-persistence-encryption/ for more details.

If you choose to use LUKS encryption, then instead of command from the manual:

`cryptsetup --verbose --verify-passphrase luksFormat /dev/sdb3`

you can use much stronger encryption/hashing related parameters, to avoid brute forcing your chosen password, eg.:

`cryptsetup --cipher aes-xts-plain64 --key-size 512 --hash sha512 --iter-time 5000 --debug --verify-passphrase luksFormat /dev/sdb3`

4. Just before unmounting the third partition according to the manual, copy this repository contents as `/run/live/persistence/sdb3/rw/opt/drivebadger`.

5. If you have access to commercial extensions, clone them into `/run/live/persistence/sdb3/rw/opt/drivebadger/config` and `/run/live/persistence/sdb3/rw/opt/drivebadger/hooks` subdirectories.

6. Boot Kali Linux from your prepared USB device and make sure that it runs properly. You will get the graphical mode by default.

7. Open the terminal, execute `sudo su -` to become root, and execute:

`cd /opt/drivebadger/2020.1 && ./install.sh`

This command does 3 things:

- installs `/etc/rc.drivebadger` as systemd service (it will run automatically on each another reboot)
- enables ssh server to also run automatically after each reboot
- disables graphical mode

