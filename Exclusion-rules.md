The main Drive Badger advantage over ad-hoc exfiltration scripts is a set of **over 400 unique exclusion rules**, which reduce the amount of files to be copied by eliminating low-value files and directories from the list, thus save typically over 95% of the time, that would be spent by "naive" script - eg. Windows system files.

Thanks to these rules, the whole [exfiltration operation](Understanding-the-boot-process) of typical office computer takes usually below 2 minutes.

That's just **speed** advantage. Check also other [advantages of Drive Badger](https://github.com/drivebadger/project/wiki/Frequently-Asked-Questions#why-ever-use-drive-badger-this-can-be-done-manually-or-by-ad-hoc-script).


## Functional groups

All rules are divided into a few functional groups. Each group can be [configured](Configuration-repositories) on Drive Badger or Mobile Badger devices separately from others:

- [`exclude-windows`](https://github.com/drivebadger/exclude-windows) - exclude Windows system files, drivers, popular OEM software, PDF readers, standard office applications (Firefox, Thunderbird, LibreOffice) and other irrelevant stuff
- [`exclude-linux`](https://github.com/drivebadger/exclude-linux) - exclude Linux system directories
- [`exclude-macos`](https://github.com/drivebadger/exclude-macos) - exclude Mac OS system directories
- [`exclude-antivirus`](https://github.com/drivebadger/exclude-antivirus) - exclude virus databases and other similar, completely irrelevant files
- [`exclude-software`](https://github.com/drivebadger/exclude-software) - exclude irrelevant files related to various common software (popular, but installed rather individually)
- [`exclude-devel`](https://github.com/drivebadger/exclude-devel) - exclude irrelevant, software development-related files
- [`exclude-user`](https://github.com/drivebadger/exclude-user) - exclude irrelevant, user-related files: multimedia (except photos), games, caches, telemetry etc.
- [`exclude-erp`](https://github.com/drivebadger/exclude-erp) - exclude ERP systems installation files


## Technical details

The actual exfiltration process is realized using [`rsync`](https://github.com/drivebadger/drivebadger/blob/master/internal/generic/rsync-partition.sh) tool, with parameters `--exclude-from` for each group.

Each functional group is maintained as separate Git repository, containing `exclude.list` file. All repositories listed above are maintained as a part od Drive Badger project, so you can rely on their timeliness and quality.

You can fork each of these repositories and maintain these forks on your own. You can even [create](Configuration-repositories#writing-your-own-excludelist-files) completely new sets of rules, and use them on your Drive Badger / Mobile Badger devices.
