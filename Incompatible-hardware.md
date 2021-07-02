# 1. Too old hardware

Hardware so old, that their BIOS doesn't support booting from USB Storage devices.

Example: Sony Vaio PCG-7V1M / VGN-FE48M (Core 2 T5500).

**Solution**: most probably, such hardware is so old and slow, that it doesn't run any centrally-managed protections. So you can almost certainly safely exfiltrate data manually from working Windows. Or pull out the internal drive and connect it to another computer.

# 2. Booting from USB devices locked at BIOS/UEFI level + BIOS/UEFI password

# 3. Booting from USB devices locked at CPU microcode level

- https://niebezpiecznik.pl/post/bezpieczenstwo-danych-na-windows-10-urzadzenia-surface/

# 4. USB ports physically disabled or damaged

For desktop computers and servers, check for USB ports on motherboard (4, 5, 9, 19 or 20-pin), eg.:
- https://www.amazon.co.uk/dp/B08GQQ4WVT/ref=sspa_dk_detail_1
- https://www.bhphotovideo.com/c/product/1060193-REG/hp_em165aa_hp_internal_usb_port.html
- https://www.newegg.com/black-en-lab-10-inch-25cm-usb-cable/p/181-01CY-00002
- https://allegro.pl/oferta/adapter-konwertera-usb-2-0-9-pin-na-usb-3-0-19p-10504075959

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

Converting offline account into Microsoft account, or logging in to another Microsoft account, won't help. **The only solution is to decrypt the drive.** It solves the risk of TPM failure and allows Drive Badger to exfiltrate data - however, reencryption is not possible.

**Untested but possible** another solution is to upgrade from Windows Home to Windows Pro, using Windows Store. This should unlock other methods of revealing recovery key, as well as unlock all Bitlocker features and settings.

Example: [HP 14s](https://www.x-kom.pl/p/645027-notebook-laptop-141-hp-14s-ryzen-7-4700-16gb-512-win10-ips.html) series of cheap laptops with AMD Ryzen and Windows 10 Home.
