## Separate standalone version

- without Kali Linux
- text-only bootloader and further boot process
- **avoid graphical mode problems** with several Dell hardware, and some incompatible graphics cards
- allow **full headless & keyboardless exfiltration** (at least since bootloader stage)
- possibly **editions for NAS devices** (based on Debian headless installer for QNAP)
- probably at the cost of no LUKS encryption of target partition

## Support for drive encryption

- VeraCrypt
- HFS+

## Support for more operating systems

- FreeBSD
- possibly other *BSD
- AIX

## New hooks (if described functionality is possible)

- look for 802.1X certificate files and passwords, try to connect to protected networks
- look for Windows password files
- look for user passwords saved in browsers
- look for ftp/sftp passwords from other programs
- is it possible to extract SMB share credentials from Windows?
    - how about AD environment?
    - how about standalone Windows + Samba server?
    - either mapped to drive letter or not, but still available to open without password
    - mapped to drive letter using separate credentials
- is it possible to assemble and exfiltrate filesystems spanning multiple drives/hosts, based on discovered data?
    - RAID 5/6/...
    - ZFS/btrfs, possibly with encryption support
    - MooseFS, Ceph, GlusterFS etc.
- look for remote MySQL/Postgres/Mongo/other credentials, to "backup" them similarly to [sf-backup](https://github.com/serverfarmer/sf-backup)

## Fixes for known problems

- properly recognize drive serial numbers behind RAID controllers
