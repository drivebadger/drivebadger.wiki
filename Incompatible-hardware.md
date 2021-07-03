# 1. Too old hardware

Hardware so old, that their BIOS doesn't support booting from USB Storage devices.

Example: Sony Vaio PCG-7V1M / VGN-FE48M (Core 2 T5500).

**Solution**: most probably, such hardware is so old and slow, that it doesn't run any centrally-managed protections. So you can almost certainly safely exfiltrate data manually from working Windows. Or pull out the internal drive and connect it to another computer.

# 2. Booting from USB devices locked at BIOS/UEFI level + BIOS/UEFI password

You can try to open the device and disconnect the internal battery. However in most new computer models, this will only reset the internal clock and some basic settings, while passwords are kept in flash memory (non-volatile).

Additionally, you won't be able to restore the previous settings, so rather don't try this, unless it's a last chance for you. Instead try to pull out the internal drive and connect it to another computer.

# 3. Booting from USB devices locked at CPU microcode level

Newer models of Microsoft Surface, that support [secured-core PC](https://www.microsoft.com/en-us/secured-corepc) architecture (eg. model [Surface Pro X for Business](https://www.microsoft.com/en-us/surface/business/surface-pro-x)), are protected against booting anything except pre-installed Windows 10. This mechanism is called Trust Boot.

Another mechanism, called Kernel DMA Protection, protects Windows from connecting M.2 drives (including through USB), that doesn't support DMA Remapping. Such devices won't be started, when connected without logged in user.

<img src="https://niebezpiecznik.pl/wp-content/uploads/2021/06/surgace2.png" width="600">

More technical details [here](https://niebezpiecznik.pl/post/bezpieczenstwo-danych-na-windows-10-urzadzenia-surface/) (in polish language).

Currently we don't offer any solutions for this.

**If you want to donate a working (not necessarily new) Surface Pro X** to allow us to work on some solution or workaround, please [contact us via mail](mailto:contact@drivebadger.com) to arrange the details.


# 4. USB ports physically disabled or damaged

See [this page](Hardware-problems-(damaged-USB-ports)).

# 5. Windows 10 Home with TPM 2.0 and pre-installed passwordless drive encryption

Required conditions:
- hardware with TPM 2.0
- pre-installed Windows 10 Home
- pre-enabled drive encryption (simplified Bitlocker) in passwordless mode (boots without asking for any passwords etc.)
- on first boot, initialized with offline account
- additional conditions may be needed

In such conditions, drive encryption is still enabled and requires data from TPM to boot. TPM failure or resetting its data from Windows TPM console, effectively destroys the Windows partition.

After logging in for the first time to offline (non-Microsoft) account:
- drive is still encrypted, but encryption is marked as "suspended"
- it is no longer possible to synchronize the recovery password with any Microsoft account
- there are no other option to get the recovery password, or change the user password

Converting offline account into Microsoft account, or logging in to another Microsoft account, won't help. **The only tested solution is to decrypt the drive.** It solves the risk of TPM failure and allows Drive Badger to exfiltrate data - however, reencryption is not possible.

**Untested but possible** another solution is to upgrade from Windows Home to Windows Pro, using Windows Store. This should unlock other methods of revealing recovery key, as well as unlock all Bitlocker features and settings.

Example: [HP 14s](https://www.x-kom.pl/p/645027-notebook-laptop-141-hp-14s-ryzen-7-4700-16gb-512-win10-ips.html) series of cheap laptops with AMD Ryzen and Windows 10 Home.
