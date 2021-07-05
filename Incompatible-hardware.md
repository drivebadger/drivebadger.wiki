# 1. Too old hardware

Hardware so old, that their BIOS doesn't support booting from USB Storage devices.

Example: Sony Vaio PCG-7V1M / VGN-FE48M (Core 2 T5500).

**Solution**: most probably, such hardware is so old and slow, that it doesn't run any centrally-managed protections. So you can almost certainly safely exfiltrate data manually from working Windows. Or pull out the internal drive and connect it to another computer.

# 2. Booting from USB devices locked at BIOS/UEFI level + BIOS/UEFI password

You can try to open the device and disconnect the internal battery. However in most new computer models, this will only reset the internal clock and some basic settings, while passwords are kept in flash memory (non-volatile).

Additionally, you won't be able to restore the previous settings, so rather don't try this, unless it's a last chance for you. Instead try to pull out the internal drive and connect it to another computer.

# 3. Booting from USB devices locked at CPU level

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

<img src="https://www.isumsoft.com/images/surface/turn-on-or-off-device-encryption-bitlocker-on-surface/turn-on-device-encryption.png" width="600">

**Solution:**
- **decrypt the drive**, by clicking "Turn off" at the above dialog (it will show a red error message, that device encryption is suspended)
- convert your local account to a new/existing Microsoft account (probably logging on to existing Microsoft account would help, but we didn't test it)
- reboot
- uninstall any McAfee software (probably it would be enough to relax the protection level for a while, but again we didn't test it)
- reboot
- go to Control Panel System menu and change both computer hostname and workgroup name (using classic dialog - note there is also a Windows 10 dialog to change the hostname only, without the option to change domain/workgroup - don't use it, instead seek for "advanced" hostname change dialog)
- reboot and wait - Windows should start encrypting the drive
- check [this address for recovery key](https://account.microsoft.com/devices/recoverykey) - it will probably be synchronized under the old hostname

After each reboot, keep the computer working for at least 5 minutes. In fact, drive encryption wasn't "factory-enabled", but is enforced by HP settings - so when you unblock the possible problems, it will turn on again automatically.

**Untested but possible** another solution is to upgrade from Windows Home to Windows Pro, using Windows Store. This should unlock other methods of revealing recovery key, as well as unlock all Bitlocker features and settings.

Example: [HP 14s](https://www.x-kom.pl/p/645027-notebook-laptop-141-hp-14s-ryzen-7-4700-16gb-512-win10-ips.html) series of cheap laptops with AMD Ryzen and Windows 10 Home.
