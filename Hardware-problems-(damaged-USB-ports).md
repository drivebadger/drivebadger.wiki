Computers with physically damaged all USB ports are rare - however they still exist in the real world. The below guide should help you choose proper cables, that could help you with such computer.

But let's start from the simplest case.


## USB ports are disabled in BIOS/UEFI (or only booting from them is disabled)

Before trying to open your computer, check very carefully, if USB ports are enabled in BIOS or UEFI configuration.

Most computer vendors allow to disable or restricts external USB ports for security reasons. Some of them, eg. newer models of Sony Vaio laptops, have 2 separate switches in BIOS configuration: to enable USB ports and to enable booting from USB ports.


## External USB ports are physically damaged, disconnected etc.

If BIOS reconfiguration wasn't enough, it's time to open the computer case.

### Tools

First of all, you should have a set of basic computer screwdrivers. Nothing special, unless you also want to deal with Apple hardware - just basic ones. For example, author of these words uses a very similar Chinese set, [bought in Poland for just $2](https://allegro.pl/oferta/wkretaki-precyzyjne-torx-imbus-srubokrety-31-sztuk-9858039586):

<img src="https://payload.pl/wp-content/uploads/2021/07/wkretaki-precyzyjne.jpg" width="250">

### Internal USB ports (on motherboard or PCIe controller cards)

What you're looking for, are **internal USB goldpin connectors**. Because of 2 main reasons:
- internal USB connectors are often always-enabled regardless of BIOS settings (especially in laptops, to connect internal keyboard)
- if someone intentionally damaged all external USB ports, there is still a chance, that internal ports are untouched

Now, there are 3 standards of USB goldpin connectors:

- male single-side 4-pin - single USB 2.0
- male double-side 9-pin - double USB 2.0
- male double-side 19-pin - double USB 3.0

In standard connectors, last pin on the right side is not connected, and last pin on the left side doesn't exist. So the example plug looks like the below example. Unfortunately, some motherboards use 5-pin, 10-pin or 20-pin (with 2 unconnected pins) connectors instead.

<img src="https://payload.pl/wp-content/uploads/2021/07/usb-9-pin.jpg" width="250">




For desktop computers and servers, check for USB ports on motherboard (4, 5, 9, 19 or 20-pin), eg.:

- https://www.amazon.co.uk/dp/B08GQQ4WVT/ref=sspa_dk_detail_1
- https://www.bhphotovideo.com/c/product/1060193-REG/hp_em165aa_hp_internal_usb_port.html
- https://www.newegg.com/black-en-lab-10-inch-25cm-usb-cable/p/181-01CY-00002
- https://allegro.pl/oferta/adapter-konwertera-usb-2-0-9-pin-na-usb-3-0-19p-10504075959




- przejściówka
- USB 3.0 uszkodzone ale 2.0 działa
- przełożenie dysku - jeśli 2.5 cala, to też na przejściówkę
