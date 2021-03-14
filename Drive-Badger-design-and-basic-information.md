# Design and usage safety

Drive Badger is built on top of Kali Linux. Thus is leverages mechanisms like:

- `udevd` and `systemd` for actual hard drive identification
- Kali persistent partitions feature, to encrypt the target partition using LUKS
- Kali Linux as such, to disguise itself (you can run anything on screen, while the attack is running in the background)

**There is no way to distinguish between Drive Badger and ordinary Kali Linux, or to prove the fact of data exfiltration**, until:

- someone knows the proper LUKS password
- it is caught in the act (including after the attack has finished, but Kali Linux is still working)
- you use the non-encrypted persistent partition (it is required for some old platforms)

# How it works

- operator connects Drive Badger USB drive to victim computer
- operator boots Live USB Encrypted Persistence
![Live](https://www.kali.org/docs/usb/usb-persistence/kali-live-usb-persistence.png)
- Kali Linux starts in text mode (at this point operator can run `startx` to enter graphics mode)
- `/etc/rc.drivebadger` script is run in background
- it enumerates all local hard drives, including RAID devices, Bitlocked-encrypted drives etc., and makes a copy of "interesting" files (based on configuration rules) to special, hidden subdirectory on persistent partition

# Configuration

Drive Badger is configured using separate repositories, that should be cloned into `/opt/drivebadger/config` directory.

There are several recognized file names:

- `bitlocker.keys` - such file should contain Bitlocker recovery keys, one per line (comments starting from `#` sign are allowed)
- `exclude.list` - contains `rsync` exclusion rules

Drive Badger can recognize and handle multiple files of each type - eg. if you split Bitlocker recovery keys into several repositories and thus several `bitlocker.keys`, it will just merge and test all keys.

# Extending functionality with hooks

Each recognized partition, between `mount` and `rsync`, is passed through series of hooks. Hooks are functional plugins, cloned into `/opt/drivebadger/hooks` directory, containing `hook.sh` script, that accepts 2 arguments:

- source path (where the partition is mounted)
- target root directory (where the exfiltrated data should be written)
