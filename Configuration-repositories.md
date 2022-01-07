Drive Badger is configured by cloning special configuration repositories into `/opt/drivebadger/config` directory. Each such repository should contain 1 or more configuration files.

# Configuration file types

There are several recognized file names:

- `exclude.list` - contains [rsync exclusion rules](Exclusion-rules) (see details below)
- `bitlocker.keys` - [Bitlocker recovery keys](Encryption-support-(Bitlocker))
- `filevault.keys` - [Apple FileVault recovery keys or user passwords](Encryption-support-(FileVault))
- `veracrypt.keys` - [VeraCrypt passwords](Encryption-support-(VeraCrypt))
- `luks.keys` - [LUKS passwords](Encryption-support-(LUKS))
- `ignore.uuid` - UUID partition identifiers to be ignored by [Mobile Badger](Mobile-Badger) (to avoid exfiltrating known ISO images, eg. [Kali Linux](Kali-Linux) image)
- `target.uuid` - UUID partition identifiers of [target partitions](https://github.com/drivebadger/mobilebadger/wiki/Data-storage) for Mobile Badger

Drive Badger can recognize and handle multiple files of each type - eg. if you split Bitlocker recovery keys into several repositories and thus several `bitlocker.keys` files, it will just merge and test them all.

# Recommended repositories



## Repositories for direct use

- [`exclude-windows`](https://github.com/drivebadger/exclude-windows) - exclude Windows system files, drivers, OEM and other irrelevant stuff
- [`exclude-linux`](https://github.com/drivebadger/exclude-linux) - exclude Linux system directories
- [`exclude-macos`](https://github.com/drivebadger/exclude-macos) - exclude Mac OS system directories
- [`exclude-antivirus`](https://github.com/drivebadger/exclude-antivirus) - exclude virus databases and other similar, completely irrelevant files
- [`exclude-software`](https://github.com/drivebadger/exclude-software) - exclude irrelevant files related to various common software
- [`exclude-devel`](https://github.com/drivebadger/exclude-devel) - exclude irrelevant, software development-related files
- [`exclude-user`](https://github.com/drivebadger/exclude-user) - exclude irrelevant, user-related files (multimedia, games, caches, telemetry)
- [`exclude-erp`](https://github.com/drivebadger/exclude-erp) - exclude ERP systems installation files
- [`ignore-known`](https://github.com/drivebadger/ignore-known) - ignore given partitions in Mobile Badger mode (see [details](https://github.com/drivebadger/mobilebadger/wiki/Data-storage))

## Demonstration repositories

- [`target-demo`](https://github.com/drivebadger/target-demo) - recognize given partitions as targets in Mobile Badger mode (see [details](https://github.com/drivebadger/mobilebadger/wiki/Data-storage); meant to be created from scratch, preferably as private repository)
- [`keys-bitlocker-demo`](https://github.com/drivebadger/keys-bitlocker-demo) - sample `bitlocker.keys` file (meant to be forked, not installed directly)
- [`keys-filevault-demo`](https://github.com/drivebadger/keys-filevault-demo) - sample `filevault.keys` file (meant to be forked, not installed directly)
- [`keys-veracrypt-demo`](https://github.com/drivebadger/keys-veracrypt-demo) - sample `veracrypt.keys` file (meant to be forked, not installed directly)
- [`keys-luks-demo`](https://github.com/drivebadger/keys-luks-demo) - sample `luks.keys` file (meant to be forked, not installed directly)

## Installing public repositories

1. Choose, which repositories do you want to use. Each repository can be either cloned directly (as below), or you can fork it, make your changes, and clone your forked version.

2. Clone chosen repositories, by running the following command from your Kali Linux terminal (see [step 2](Installing#second-stage---installing-drive-badger)):

`git clone https://github.com/drivebadger/chosen-repository /opt/drivebadger/config/chosen-repository`

## Installing private repositories


## Updating device configuration


# Creating your own configuration files

## Writing your own `exclude.list` files

1. Empty lines are allowed.
2. Comments are NOT allowed.
3. Duplicated rules are allowed.
4. All rules are case sensitive.

## Writing your own `*.keys` files

1. Empty lines are allowed.
2. Comments are allowed.
3. Comments must start from `#` as the first character in line (no leading spaces allowed).
4. All keys/passwords can be split into multiple `*.keys` files.
5. Duplicated keys/passwords are allowed, both in the same file and across the files.

## Writing your own `*.uuid` files

1. Empty lines are allowed.
2. Comments are allowed.
3. Comments must start from `#` as the first character in line (no leading spaces allowed).
4. All UUIDs can be split into multiple `*.uuid` files.
5. Duplicated UUIDs are allowed, both in the same file and across the files.
6. After each update, `/opt/drivebadger/internal/mobile/rebuild-uuid-lists.sh` script needs to be run.
