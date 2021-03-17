Drive Badger is configured using separate repositories, that should be cloned into /opt/drivebadger/config directory. Each such repository should contain 1 or more configuration files.

## Configuration file types

There are several recognized file names:

- bitlocker.keys - such file should contain Bitlocker recovery keys, one per line (comments starting from # sign are allowed)
- exclude.list - contains rsync exclusion rules

Drive Badger can recognize and handle multiple files of each type - eg. if you split Bitlocker recovery keys into several repositories and thus several bitlocker.keys, it will just merge and test all keys.
