## On HP desktop/laptop with TPM 2.0, pre-installed Windows 10 boots without any passwords, but Drive Badger sees the drive as Bitlocker-encrypted

New HP computers (at least since 2019), that are sold with pre-installed Windows 10, come with pre-enabled Bitlocker drive encryption in passwordless mode (the only authentication key is stored in TPM 2.0 module). So the computer boots without asking user for password, but when booted from external drive, Windows partition is encrypted.

**The solution** is to obtain Bitlocker recovery key, and add it to Drive Badger [Bitlocker keys configuration](Encryption-support-(Bitlocker)):

1. Windows 10 Pro - there are many methods to do this, just follow [the instructions](https://support.microsoft.com/en-us/windows/finding-your-bitlocker-recovery-key-in-windows-10-6b71ad27-0b89-ea08-f143-056f5ab347d6).

2. Windows 10 Home uses a simplified, restricted and unbranded version of Bitlocker, with only one method to recover the key: synchronize it with Microsoft account. When done properly, you will find the key [at this address](https://account.microsoft.com/devices/recoverykey). However this requires proper initialization of the computer - if once done wrong, it is no longer possible to synchronize the recovery key, and it can't be fixed. In such cases, [the only tested solution is to decrypt the drive](https://github.com/drivebadger/drivebadger/wiki/Incompatible-hardware#5-windows-10-home-with-tpm-20-and-pre-installed-passwordless-drive-encryption).

Example: [HP 14s](https://www.x-kom.pl/p/645027-notebook-laptop-141-hp-14s-ryzen-7-4700-16gb-512-win10-ips.html) series of cheap laptops with AMD Ryzen and Windows 10 Home.
