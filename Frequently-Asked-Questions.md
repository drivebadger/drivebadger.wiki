### What if I get caught in the action?

Do whatever's possible to **either turn off the computer, or disconnect the USB drive with Drive Badger**. Persistent partition is encrypted to protect exfiltrated data from being accessed by any third party person - but also to protect you from being proven guilty of data exfiltration, industrial espionage etc.

**There is no way to distinguish between Drive Badger and ordinary Kali Linux, or to prove the fact of data exfiltration**, until:

- someone knows the proper LUKS password (remember about https://xkcd.com/538/)
- it is caught in the act (including after the attack has finished, but Kali Linux is still working)
- you use the non-encrypted persistent partition (it is required for [some old platforms](LUKS-performance#list-of-hardware-found-problematic))

Of course, you will still need to find a good explanation, why you tried to run Kali Linux Live on someone's computer without even asking for permission.


### Should I choose 32-bit or 64-bit version of Kali Linux?

For "production" use (against real targets), you should always have 2 drives, with both versions:

- 32-bit version - this version can be run on both 32-bit, and most 64-bit computers, so it is more universal (however since 2020, with each month there are more and more new UEFI-based computers and servers, that can't boot 32-bit images - eg. Dell PowerEdge T-series models made at least since 2020)
- 64-bit version - this version will run on any 64-bit computer or server, including the newest ones, but won't run on 32-bit hardware at all


### Which USB drive model should I choose, and why?

See [recommended hardware](Recommended-hardware), this is our curated list of 3 pen drive models, and 6 external SSD drive models, with explanations, **when** should you choose which model.


### Why Drive Badger doesn't wait for full network configuration?

Systemd configuration for `rc-drivebadger` service requires only drives/filesystems related configuration, and running rsyslog.

It doesn't wait for DHCP or full network configuration, which can result in identifying computers only after model name, without IP address - however this behavior is intentional. Instead it sleeps for 15 seconds (+additional 20 in case if graphical mode is running) to give time to the network stack, to configure itself and get the IP address from DHCP.

Such behavior prevents waiting very long, possibly indefinitely, in case of network problems (eg. Wifi-only - remember that Kali doesn't have your Wifi password).
