Ta strona opisuje typowe problemy związane z uruchomieniem procesu eksfiltracji danych, dotyczące tylko sprzętu Lenovo (głównie laptopów).

Jeśli masz problem i nie możesz znaleźć tu jego opisu, zajrzyj też do [tego artykułu](Problemy-ze-sprzetem-(uniwersalne)) (opisuje on problemy uniwersalne, które występują **również** na sprzęcie Lenovo).


## Nie mogę dostać się do konfiguracji BIOS ani boot menu



Lenovo laptops have a few different ways of entering boot menu ([see here](https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/lenovo-v-series-laptops/v14-iil/solutions/ht500216-recommended-way-to-enter-bios-ideapad)):

1. Models with "Novo Button" require just turning on the laptop using Novo Button instead of regular Power button:

<img src="https://download.lenovo.com/km/media/images/HT500216/6_20160509100459.jpg">

then, special menu will appear and allow user to enter BIOS setup, Boot menu, hardware tests etc.


2. Models without "Novo Button" are more complicated - some of them don't have Boot menu at all. Instead they require:

- connecting USB drive (it has to be detected during entering setup)
- entering BIOS setup by pressing F2 during laptop start
- disabling "Fast boot" option in setup
- permanent reordering drives, so Drive Badger USB drive is above internal hard drive
- saving changes and exiting setup

When done too slow, this may lead to accidentally running Windows - which in turn can have 2 consequences:

- Windows will see the connected USB device (without any filesystems) and register its model and serial number - so it can be proved later, that this particular USB device was connected to this particular computer
- any security software running on this Windows can report multiple Windows reboots as "unusual event" or something similar - especially if it's done outside "office hours" (eg. at night)

To avoid this, you should carefully observe the boot process, and be ready to immediately disconnect the USB device, when you see the Windows boot spinner.