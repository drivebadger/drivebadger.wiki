
## How long the attack will take?

It depends on:

- fast vs slow computer (in general)
- [USB 3.0 vs 2.0 port](Hardware-problems-(universal))
- [external SSD drive vs slower pen drive](Recommended-hardware)
- amount of local data to exfiltrate
- are there any network shares available to exfiltrate?

On fast computer, with one of recommended external SSD drives, connected to USB 3.0 port, with the amount of data typical for CxO or office worker, **the whole attack phase should take below 1 minute**.

On slow computer, with the same external SSD drive, but connected to USB 2.0 port, and with the amount of data typical to software developer with lots of projects in progress, the whole attack phase takes usually [between 10 and 20 minutes](LUKS-performance).
