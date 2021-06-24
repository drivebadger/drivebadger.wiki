## Separate standalone version

- without Kali Linux
- text-only bootloader and further boot process
- **avoid graphical mode problems** with several Dell hardware, and some incompatible graphics cards
- allow **full headless & keyboardless exfiltration** (at least since bootloader stage)
- possibly **editions for NAS devices** (based on Debian headless installer for QNAP)
- probably at the cost of no LUKS encryption of target partition

## Support for drive encryption

- VeraCrypt
- HFS+ (older Mac OS)
- ESET Endpoint Encryption / FDE (Windows)

## Support for more operating systems (and disk partition schemes)

- FreeBSD
- possibly other *BSD
- AIX

## Support for 802.1X

- look for 802.1X certificate files and passwords
- try to connect to protected networks
- postpone executing all other hooks, until all drives are processed

## Support for RAID and network filesystems

- is it possible to assemble and exfiltrate filesystems spanning multiple drives/hosts, based on discovered data?
- RAID 5/6/...
- ZFS/btrfs, possibly with encryption support
- MooseFS, Ceph, GlusterFS etc.

## New hooks (if described functionality is possible)

### existing hook-wcxftp

- rewrite Python 2.x-based code to Python 3


### ssh keys

- scan for ~/.ssh/id_rsa or other ssh private keys (parse ~/.ssh/config)
- parse .bash_history and .zsh_history for connections using keys
- try to find frameworks like Ansible and parse their configuration
- use preconfigured keys from repository
- finally, try to exfiltrate other machines via ssh:

### passwords

- look for user passwords saved in browsers
- look for ftp/sftp passwords from other programs
- look for remote MySQL/Postgres/Mongo/other credentials, to "backup" them similarly to [sf-backup](https://github.com/serverfarmer/sf-backup)

### others

- look for Windows password files
- is it possible to extract SMB share credentials from Windows?
    - how about AD environment?
    - how about standalone Windows + Samba server?
    - either mapped to drive letter or not, but still available to open without password
    - mapped to drive letter using separate credentials

## Fixes for known problems

- properly recognize drive serial numbers behind RAID controllers
