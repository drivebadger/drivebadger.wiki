## Overview

LUKS encryption scheme is based mainly on AES-256 algorithm. AES, or more precisely Rijndael, was chosen because it combines expected security level with very good encryption and decryption performance. Since it is relatively easy to implement, several hardware acceleration solutions were made, including [AES-NI extension for modern CPUs](https://www.cyberciti.biz/faq/how-to-find-out-aes-ni-advanced-encryption-enabled-on-linux-system/).

Drive Badger uses LUKS encryption to protect exfiltrated data, stored on Kali Linux Persistent partition, from being accessed by any third party person.

## LUKS vs no encryption

On AES-NI-compatible CPUs, LUKS encryption costs more intensive CPU usage

 - but since the computer is booted into console-only Kali Linux, this is not a problem (unless you try to work in graphical mode, or run other CPU-intensive applications). It shouldn't however affect write speed.

Just to make sure, we performed some real tests:

- Core 2 Duo E8400, 4GB RAM (standard Dell OptiPlex 780)
- copying from Samsung SSD 850 EVO 500GB
- copying to Samsung Portable SSD T5 1TB USB 3.1, connected to USB 2.0 port
- set of files: Windows 10 Home + Visual Studio with many additional tools + Embarcadero RAD Studio, 27GB of data in ~134000 files (after applying rsync exclusions)

1. No encryption - 14m 5s.
2. LUKS encryption - 14m 2s. CPU usage and system load were noticeably bigger.

You can see more interesting benchmarks here: https://www.phoronix.com/scan.php?page=article&item=ubuntu-1804-encrypt&num=2
