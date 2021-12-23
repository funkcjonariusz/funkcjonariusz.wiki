Ta strona opisuje typowe problemy związane z uruchomieniem procesu eksfiltracji danych, dotyczące tylko sprzętu Lenovo (głównie laptopów).

Jeśli masz problem i nie możesz znaleźć tu jego opisu, zajrzyj też do [tego artykułu](Problemy-ze-sprzetem-(uniwersalne)) (opisuje on problemy uniwersalne, które występują **również** na sprzęcie Lenovo).

## Nie mogę dostać się do konfiguracji BIOS ani boot menu

Laptopy Lenovo dzielą się na 2 kategorie, w zależności od sposobu uruchamiania [menu rozruchowego](https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/lenovo-v-series-laptops/v14-iil/solutions/ht500216-recommended-way-to-enter-bios-ideapad):

1. Modele z przyciskiem "Novo" - wejście do menu rozruchowego możliwe jest po uruchomieniu ich za pomocą tego właśnie przycisku, zamiast przycisku zasilania:

<img src="https://download.lenovo.com/km/media/images/HT500216/6_20160509100459.jpg">

pokazuje się wówczas specjalne menu, pozwalające na przejście do konfiguracji BIOS, uruchomienie menu rozruchowego, uruchomienie testów sprzętu, bądź uruchomienie zainstalowanego systemu operacyjnego w normalnym trybie.

2. Modele bez przycisku "Novo" - niektóre z nich w ogóle nie mają żadnego menu rozruchowego. Postępowanie z takimi modelami:

- podłącz dysk USB (musi być wykryty podczas wchodzenia do konfiguracji BIOS)
- wejście do konfiguracji BIOS po wciśnięciu F2 podczas startu laptopa
- wyłączenie w konfiguracji opcji "Fast boot"
- przestawienie kolejności ...


- permanent reordering drives, so Drive Badger USB drive is above internal hard drive
- saving changes and exiting setup

When done too slow, this may lead to accidentally running Windows - which in turn can have 2 consequences:

- Windows will see the connected USB device (without any filesystems) and register its model and serial number - so it can be proved later, that this particular USB device was connected to this particular computer
- any security software running on this Windows can report multiple Windows reboots as "unusual event" or something similar - especially if it's done outside "office hours" (eg. at night)

To avoid this, you should carefully observe the boot process, and be ready to immediately disconnect the USB device, when you see the Windows boot spinner.