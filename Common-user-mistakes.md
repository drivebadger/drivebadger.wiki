### I see "error while loading shared libraries: libsomething.so.1: cannot open shared object file: No such file or directory" or similar messages

This will happen if you connect more than one Drive Badger USB devices to the same computer. Or if you use separate USB devices for Drive Badger boot drive and persistent partition.

**Solutions:**

- Make sure that you connect only one Drive Badger USB device and reboot the computer.
- If you do this for some specific reason, try to run these commands:

```
cd /opt/drivebadger/internal/kali
./main.sh
```

This will run Drive Badger in the foreground (blocking the console) - but it should mostly work (without support for some drive encryption schemes).
