# I want to attack company X, that has eg. 5000 employees. How should I start?

## Legal aspects

Just for sure: do you represent the eligible entity? Please read [this page](Frequently-Asked-Questions-(legal)), **before** you go any further.

## Plan the whole operation.

Exfiltrating ~5000 computers is a big challenge. Demanding technically, but also physically. To properly execute attack of this size, you will need:

- more than one Drive Badger USB drive (see below)
- more than one attack operator involved (divided into specializations or areas)
- to gather as much information as possible
- a good plan

Let's start from gathering information. What you need to know before starting planning, are:

- physical locations: buildings, floors, locations of interesting departments (obviously **you need to know, where to find the interesting computers**, instead of just exfiltrating everything randomly found in the building)
- how many interesting computers there are on which floor / building segment?
- types of computers: desktops vs laptops vs servers, Windows vs Linux vs Mac
- where software developers, graphics and marketing specialists are located (or other positions, that typically have faster computers, but store much more data on them)
- which computers are "interesting" and why? which aren't? are there any "conditionally interesting" computers?
- from "interesting" computers, which are the most important ones?
- what about their drive encryption policies? do they also encrypt drives in computers that are left in the office? or just in laptops that are taken home?
- are you able to get (eg. buy from IT employee) recovery codes for encrypted drives? maybe they use recovery codes based on computer serial numbers - are you able to get such serials, eg. for newly bought computers?
- are you able to calculate the possible schemes of generating recovery codes from serial numbers, and safely verify them on a few different computers before going any further with the attack?
- are you looking for something particular? or just for anything useful/valuable?
- what about cameras and other forms of physical security? for example access cards allowing access to certain rooms only? how to circumvent all of these?
- are there multiple physical routes between important locations? which ones are unprotected? what about fire exits?
- what about people? this is often the weakest point of all security plans, but you still to work on the details

Having all this information, you can start thinking about a plan (planning is however far beyond the scope of this page).


## Choose the proper hardware

1. At this size of attack, you definitely need fast and rock solid hardware. Look at our curated list of [recommended hardware](Recommended-hardware), but skip sections about pen drives and magnetic drives. Start reading from "Samsung Portable SSD T5" and consider only models listed there.

2. To exfiltrate such big number of computers, you will need many USB devices:

    - because you need to parallelize the whole operation - eg. each floor or building segment done simultaneously
    - because you need to exfiltrate 3 different hardware architectures:
        - 64-bit, known as `x86_64` or `amd64` - later referred as "standard", since most hardware in use at 2021 have this architecture
        - [32-bit](Frequently-Asked-Questions-(technical)#should-i-choose-32-bit-or-64-bit-version-of-kali-linux), known as `i386`, `i586`, `i686`, `ix86` or simply "Intel" - older computers (before 2010), but also small computers with Intel Atom CPU
        - `ARM64` - used in the newest [Mac M1 CPUs](https://www.apple.com/mac/m1/)
    - and you need to combine these architectures with:
        - NVME drives - to speed up data transfers (but only on computers that support NVMe)
        - Thunderbolt drives (to speed up transfers on Mac models with Thunderbolt 3)

3. This gives you from 3 to 6 drive configurations, that you need to prepare before the attack:

    - 64-bit Kali Linux on USB drive (this configuration will probably handle 80-95% of computers)
    - 32-bit Kali Linux on USB drive (only as a backup for old/small computers with 32-bit CPU)
    - ARM64 Kali Linux on Thunderbolt drive (to handle Mac M1 computers)
    - 64-bit Kali Linux on NVMe drive (**optional**, to speed up the exfiltration process on computers with lots of data)


therefore, don't be afraid to mix many USB drive brands, models, capacities and colors. For example, Samsung Portable SSD T5 is available in different colors:

<img src="https://img.us.news.samsung.com/us/wp-content/uploads/2019/06/14102533/T5_AllColors_webversion.jpg" width="350">

## Think about personal security

**There is no way to distinguish between Drive Badger and ordinary Kali Linux, or to prove the fact of data exfiltration**, until:

- someone knows the proper LUKS password to your persistent partitions
- it is caught in the act (including after the attack has finished, but Kali Linux is still working)
- you use the non-encrypted persistent partition
- someone finds any form of "documentation" of the attack (eg. instructions written on individual drives)

Because of the last reason, it is much safer to operate only on multiple drive models and colors, than write **anything** on them. As part of risk mitigation plan, all USB devices and other equipment should look as generic as possible: no personalizing, no instructions, no numbers etc.

**The rule of thumb: any device used for the attack, in case of being lost (left or found during search) should NOT suggest, that there are more devices to be found, or there is some plan, action in progress etc.**

## Choose proper capacities and speeds

Since you paralellize the operation, you don't always need 2 TB drives. In real life scenarios, it's better to have **more smaller** drives, than **fewer biggest** ones:

- the more drives, the faster the attack (more computers can be exfiltrated at once)
- both risk and cost impact of losing one of the drives is smaller
- remember about 3 different hardware architectures?


- for most computers, "standard" 64-bit version of Drive Badger will be enough - however you may also need:
    - NVMe drives - to speed up exfiltration of newer computers
    - Thunderbolt drives - to speed up exfiltration of Macs (2019 and older models)
- additionally you will probably need:
    - Mac M1 drives (Thunderbolt or plain USB, not NVMe) - to exfiltrate the newest [M1-based Macs](https://www.apple.com/mac/m1/)
    - standard 32-bit drives - to exfiltrate older computers that can't run 64-bit software (mostly [Dell](Hardware-problems-(Dell)#kali-linux-shows-black-screen-instead-of-booting))

**General advice**: each involved attack operator should have **at least 3 standard drives** (where "standard" refers to his/her part of the attack - eg. operator A can be responsible for exfiltrating Windows computers in HR department, while operator B for Board floor with 90% of Macs) **+ 1 32-bit drive** (for unexpected cases).

## further
