### First stage - installing Kali Linux

1. Download Kali Linux Live from [here](https://www.kali.org/downloads/). You can choose:

- 32-bit version - this version can be run on both 32-bit, and most 64-bit computers, so it is more universal (however since 2020, with each month there are more and more new UEFI-based computers and servers, that can't boot 32-bit images - eg. Dell PowerEdge T-series models made at least since 2020)
- 64-bit version - this version will run on any 64-bit computer or server, including the newest ones, but won't run on 32-bit hardware at all

2. Write the downloaded image to your chosen USB device (at least 8GB required just for testing, but 240GB-2TB [recommended](Recommended-hardware) for "production" usage):

`dd if=kali-linux-2021.1-live-amd64.iso of=/dev/sdb status=progress`

3. Create the third partition on that USB device (preferably [LUKS-encrypted](LUKS-performance)):

- if you use Windows, boot into Kali Linux
- if you use Linux, you can do it straight from your computer

The exact instructions can be found [here](https://www.kali.org/docs/usb/usb-persistence/) - however we suggest to setup stronger encryption parameters, to avoid brute forcing your chosen password:

`cryptsetup --cipher aes-xts-plain64 --key-size 512 --hash sha512 --iter-time 5000 --debug --verify-passphrase luksFormat /dev/sdb3`

### Second stage - installing Drive Badger

1. Boot into your new Kali Linux (in persistent mode), make sure that you have working Internet connection, and type (as root):

```
apt update
apt install git
git clone https://github.com/drivebadger/drivebadger /opt/drivebadger
cd /opt/drivebadger/2020.1
./install.sh
```

2. Now you need to clone all chosen [configuration repositories](Configuration-repositories) and [hook repositories](Hook-repositories) into respectively `/opt/drivebadger/config` and `/opt/drivebadger/hooks` directories. This includes also your own (or 3rd party) repositories outside [drivebadger Github namespace](https://github.com/drivebadger).


5. If you have access to commercial extensions, clone them into `/run/live/persistence/sdb3/rw/opt/drivebadger/config` and `/run/live/persistence/sdb3/rw/opt/drivebadger/hooks` subdirectories.

6. Boot Kali Linux from your prepared USB device and make sure that it runs properly. You will get the graphical mode by default.

7. Open the terminal, execute `sudo su -` to become root, and execute:

`cd /opt/drivebadger/2020.1 && ./install.sh`

This command does 3 things:

- installs `/etc/rc.drivebadger` as systemd service (it will run automatically on each another reboot)
- enables ssh server to also run automatically after each reboot
- disables graphical mode

