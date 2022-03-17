Drive Badger is able to recursively exfiltrate virtual machines on VMware and Hyper-V virtual servers.

This feature is implemented in:
- [`hook-virtual`](https://github.com/drivebadger/hook-virtual) - hook searching for virtual drive image files (`*.vmdk` for VMware, `*.vhd` and `*.vhdx` for Hyper-V), mounting them just like local drives, and recursively exfiltrating contents
- [`exclude-virtual`](https://github.com/drivebadger/exclude-virtual) - [rules](Exclusion-rules) excluding these files from standard rsync exfiltration



