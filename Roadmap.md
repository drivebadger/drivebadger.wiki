1. Standalone version:

- without Kali Linux
- text-only bootloader and further boot process
- **avoid graphical mode problems** with several Dell hardware, and some incompatible graphics cards
- allow **full headless & keyboardless exfiltration**
- possibly **editions for NAS devices** (based on Debian headless installer for QNAP)
- probably at the cost of no LUKS encryption of target partition

2. Support for drive encryption:

- VeraCrypt
- LUKS

3. Fix known problems:

- properly recognize drive serial numbers behind RAID controllers
