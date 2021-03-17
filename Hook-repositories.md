Each partition recognized by Drive Badger during attack, between `mount` and `rsync`, is passed through series of hooks. Hooks are functional plugins, cloned into `/opt/drivebadger/hooks` directory, processing given filesystem in some more intelligent way, than just copying all data.

### Technical details

Each hook repository must contain `hook.sh` script, accepting 2 arguments:

- source path (where the partition is mounted)
- target root directory (where the exfiltrated data should be written)
