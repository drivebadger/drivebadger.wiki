Drive Badger is able to automatically detect and decrypt Bitlocker-encrypted partitions, but only using **recovery keys**. It doesn't support other Bitlocker methods: PIN, password, FVEK files, TPM interactions etc., as these methods cannot be automated.

## How to provide decryption keys?

See [bitlocker-demo](https://github.com/drivebadger/bitlocker-demo) repository. It contains a sample `bitlocker.keys` file.

You can configure multiple such repositories - each such repository should:

- be cloned to `/opt/drivebadger/config/bitlocker-yourchosenname` local directory on your Drive Badger persistent partition
- contain `bitlocker.keys` file with proper contents (see demo repository)

Local directory doesn't need to contain `.git` subdirectory, in fact it can be just "floating" directory (created by hand or script, without repository). However if it does, then you can update it automatically using `/opt/drivebadger/update.sh` (in just 1 step for all repositories).

## `bitlocker.keys` file format

`bitlocker.keys` file can contain:

- Bitlocker recovery keys, one per line
- comments starting from `#` sign (without leading spaces)
- empty lines

Example `bitlocker.keys` file:

```
# my laptop 1
123456-123456-123456-123456-123456-123456-123456-123456

# my laptop 2
987654-321987-987654-321987-987654-321987-987654-321987
```
