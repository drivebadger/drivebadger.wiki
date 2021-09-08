While Drive Badger's main functionality is data exfiltration, it is also able to make changes to the copied filesystem: create files or directories, write data into them, rename, delete etc. This feature is called filesystem injection and is done by "injectors". See [injectors-playground](https://github.com/drivebadger/injectors-playground) repository for example scripts.

## Injectors

Injectors are simple scripts, located inside `/wrzuty/drivebadger/injectors` directory, that are executed:

- after completing data exfiltration from given partition (or network share), and
- after remounting it to read/write mode (if possible)

Injector is a directory containing `injector.sh` script, and possibly other files (eg. photos to copy to particular drive). The script receives the path to mounted partition as `$1` argument and can do anything within this path. However there are some limitations:

- **there is no "undo" operation**
- filesystem ACLs are disabled (not enforcing anything, and also impossible to edit)
- filesystem is mounted in case-sensitive mode, even NTFS (so eg. `C:\Windows` and `C:\WINDOWS` are not the same)
- advanced OS-specific features (eg. [NTFS Alternate Data Streams](https://blog.malwarebytes.com/101/2015/07/introduction-to-alternate-data-streams/) are inaccessible)
