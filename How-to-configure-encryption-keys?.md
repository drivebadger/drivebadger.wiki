## I want to attack company X, and I already have a list of ~1700 recovery keys for encrypted drives in employees' computers, bought from IT employee. What should I do next?

### Legal aspects

Just for sure: do you represent the eligible entity? Please read [this page](Frequently-Asked-Questions-(legal)), **before** you go any further.

### Plan the whole operation.

Exfiltrating ~1700 computers is a big challenge. Technically, but also physically, to handle all these computers, not forgetting something etc.

To handle such large operation, you will need:

- more than one Drive Badger USB drive (see below)
- more than one attack operator involved (probably including many specializations)
- good plan


##### Work in progress:

- floors, departments
- types of computers: Windows vs Mac, servers etc.
- how many computers on which floor (around)
- where software developers, graphics specialists, marketings etc. are sitting (more data)
- where are key computers (most important targets)
- cameras and how to avoid (area vs maintenance people)



### Choose the proper hardware

1. At this size of attack, you definitely need fast and rock solid hardware. Look at our curated list of [recommended hardware](Recommended-hardware), but forget sections about pen drives and magnetic drives. Start reading from "Samsung Portable SSD T5" and consider only models listed there.

2. To exfiltrate such big number of computers, you will need many USB devices:

    - because you need to exfiltrate [both 32-bit and 64-bit](Frequently-Asked-Questions-(technical)#should-i-choose-32-bit-or-64-bit-version-of-kali-linux) computers, including Macs, possibly including the newest Mac M1 CPUs
    - because you need to parallelize the whole operation

so don't be afraid to mix many USB drive models. Also, particularly Samsung Portable SSD T5 is available in different colors:

<img src="https://img.us.news.samsung.com/us/wp-content/uploads/2019/06/14102533/T5_AllColors_webversion.jpg" width="350">

### Think about potential consequences - and how to avoid them

**There is no way to distinguish between Drive Badger and ordinary Kali Linux, or to prove the fact of data exfiltration**, until:

- someone knows the proper LUKS password to your persistent partitions
- it is caught in the act (including after the attack has finished, but Kali Linux is still working)
- you use the non-encrypted persistent partition
- someone finds any form of "documentation" of the attack (eg. instructions written on individual drives)

Because of the last reason, it is much safer to operate only on multiple drive models and colors, than write **anything** on them.

### Choose proper capacities and speeds

Since you paralellize the operation, you don't always need 2 TB drives. In real life scenarios, it's better to have **more smaller** drives, than just a few biggest ones:

- the more drives, the faster the attack
- both risk and cost impact of losing one of the drives is smaller
- for most computers, "standard" 64-bit version of Drive Badger will be enough - however you may also need:
    - NVMe drives - to speed up exfiltration of newer computers
    - Thunderbolt drives - to speed up exfiltration of Macs (2019 and older models)
- additionally you will probably need:
    - Mac M1 drives (Thunderbolt or plain USB, not NVMe) - to exfiltrate the newest [M1-based Macs](https://www.apple.com/mac/m1/)
    - standard 32-bit drives - to exfiltrate older computers that can't run 64-bit software (mostly [Dell](Hardware-problems-(Dell)#kali-linux-shows-black-screen-instead-of-booting))

**General advice**: each involved attack operator should have **at least 3 standard drives** (where "standard" refers to his/her part of the attack - eg. operator A can be responsible for exfiltrating Windows computers in HR department, while operator B for Board floor with 90% of Macs) **+ 1 32-bit drive** (for unexpected cases).

### further
