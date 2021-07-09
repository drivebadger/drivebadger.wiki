## I want to attack company X, and I already have a list of ~5000 recovery keys for encrypted drives in employees' computers, bought from IT employee. What should I do next?

### Legal aspects

Just for sure: do you represent the eligible entity? Please read [this page](Frequently-Asked-Questions-(legal)), **before** you go any further.

### Preparing

Exfiltrating so many computers is a big challenge. And it requires a plan. Make sure that you read also [this page](Planning-the-big-attack), about gathering information and calculating drive capacities required for a successful attack.

### Ok, let's start

Currently Drive Badger supports the following drive encryption schemes:

- [Bitlocker](Encryption-support-(Bitlocker)) - with recovery keys looking like this: `123456-123456-123456-123456-123456-123456-123456-123456`
- [Apple FileVault](Encryption-support-(FileVault)) - with recovery keys looking like this: `ABCD-1234-5678-90AB-CDEF-1234` and user supplied passwords
- [VeraCrypt](Encryption-support-(VeraCrypt)) - with single user supplied password, eg. `MyVCBootPassword123`
- [LUKS](Encryption-support-(LUKS)) - with up to 8 user supplied passwords, eg. `R3c0ve4y_p@sSw0rd`

So, first of all, you need to check your list of keys and, looking at their length and structure, **split them into Bitlocker, FileVault, LUKS, and possibly other keys/passwords, putting them into proper files**:

- [`bitlocker.keys`](https://github.com/drivebadger/keys-bitlocker-demo)
- [`filevault.keys`](https://github.com/drivebadger/keys-filevault-demo)
- [`veracrypt.keys`](https://github.com/drivebadger/keys-veracrypt-demo)
- [`luks.keys`](https://github.com/drivebadger/keys-luks-demo)

Next, you should put these files into Git repositories:

- create 3 or more private Git repositories (follow the structure of demo repositories linked above)
- using `/opt/drivebadger/internal/git/key.sh` script create ssh keys named after created repositories
- register generated public keys as deployment keys for associated repositories
- look at the end of `/opt/drivebadger/internal/git/pull.sh` script, at first `git pull` command (with variables):
    - assemble the similar `git clone` commands for your repositories
    - clone them into `/opt/drivebadger/config` directory on all your Drive Badger devices

If you did it properly, you'll be able to pull all future changes just by executing `/opt/drivebadger/update.sh` script. You can test it now by executing it and:

- if it asks you for password, or print something like "Permission denied", then you did something wrong with deployment key(s)
- it it just prints "Already up to date." for each repository, your Drive Badger device is ready

### Protections against untrustworthy attack operators

Choosing the right people for the attack operator role is beyond the scope of this page. However, the below advices can help you reduce impact of choosing the wrong person:

1. You can split your key lists into any number of individual repositories you want - for example you can split all Bitlocker keys into separate `bitlocker.keys` files for each building and floor. This way, attack operator assigned to floors 7 and 8 will receive Drive Badger devices with deployed only "his" keys, instead of all.

2. It is wise to register separate Git deployment keys for each Drive Badger device - this way you will be able to "disconnect" any device from future updates in case when it falls into the wrong hands.

3. Finally, you can totally skip the deployment using Git repositories and write your own process oF deploying particular keys to particular devices - just make sure to visit [this page](Configuration-repositories) to see, what configuration files do you need, and how they should be organized.
