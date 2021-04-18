## I want to attack company X, and I already have a list of ~5000 recovery keys for encrypted drives in employees' computers, bought from IT employee. What should I do next?

### Legal aspects

Just for sure: do you represent the eligible entity? Please read [this page](Frequently-Asked-Questions-(legal)), **before** you go any further.

### Preparing

Exfiltrating so many computers is a big challenge. And it requires a plan. Make sure that you read also [this page](Planning-the-big-attack), about gathering information and calculating drive capacities required for a successful attack.

### Ok, let's start

Currently Drive Badger supports the following drive encryption schemes:

- [Bitlocker](Bitlocker-support) (using recovery keys)
- [Apple FileVault](FileVault-support) (using recovery keys and user passwords)
- [LUKS](LUKS-support) (using passwords for all 8 key slots)

All these encryption schemes have one thing in common: the "encrypted key", from user perspective, has a form of 1-line text (instead of binary keyfiles, PEM encoded files etc.):

- for Bitlocker, example recovery key looks like this: `123456-123456-123456-123456-123456-123456-123456-123456`
- for FileVault, example recovery key looks like this: `ABCD-1234-5678-90AB-CDEF-1234`
- for FileVault and LUKS, example passwords are created by user and can have different forms, eg. `R3c0ve4y_p@sSw0rd-f0r-my-1@pt0p`