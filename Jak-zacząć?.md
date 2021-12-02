## Requirements

To use Drive Badger, you need at least one USB drive:
- for learning and testing, you can use absolutely any USB drive, that has at least 4 GB capacity
- for real attacks, you should read [Recommended hardware](Polecany-sprzet) - you will find the detailed explanation of differences between cheap pen drives and more expensive external SSD drives, as well as our hardware recommendations


## Installing

[Here](Instalacja) you can find the installation manual, divided between installing [Kali Linux](Kali-Linux) and Drive Badger itself. If you don't need to customize anything, here you can find the complete install script. This is the minimum.

Now, to really understand Drive Badger, you should also read about:

- [configuration repositories](Konfiguracja) - this is the way of configuring Drive Badger devices (choosing most relevant exclude rules, and configuring recovery keys for [Bitlocker](Szyfrowanie-dyskow-(Bitlocker)), [Apple FileVault](Szyfrowanie-dyskow-(FileVault)), [LUKS](Szyfrowanie-dyskow-(LUKS)) and [VeraCrypt](Szyfrowanie-dyskow-(VeraCrypt)))
- [hook repositories](Hooki) - this is the way of extending Drive Badger with additional functionality


## Ok, I have a prepared drive. How to use it?

- shutdown the operating system on target computer
- connect the USB drive - preferably to USB 3.0 port
- boot the computer from connected USB drive:
  - on PC, try pressing F12, F11, F9 or F2 during pre-boot process, and then choosing the connected drive from boot menu (if you can't get into boot menu, look for your computer model [here](Rozwiazywanie-problemow))
  - on Mac, follow [these simple instructions from Apple](https://support.apple.com/pl-pl/guide/mac-help/mchlp1034/mac)
- on the following screen, choose option Live USB Encrypted Persistence
<img src="https://www.kali.org/docs/usb/usb-persistence/kali-live-usb-persistence.png" width="550">

- after few seconds, you'll be asked for password - enter it
- after a while, attack will start automatically in the background, while you will get the text console - you can use it as a disguise, or to show [attack progress](Understanding-the-boot-process) in the realtime
