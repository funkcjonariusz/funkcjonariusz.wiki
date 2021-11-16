# TODO: translate

# 1. Zbyt stary sprzęt

Komputer tak stary, że jego BIOS jeszcze nie wspiera [rozruchu](https://github.com/drivebadger/drivebadger/wiki/Understanding-the-boot-process) z urządzeń USB.

Przykład: Sony Vaio PCG-7V1M / VGN-FE48M (Core 2 T5500).

**Rozwiązanie**: z dużym prawdopodobieństwem możesz założyć, że na tak przestarzałym sprzęcie nie działa żadna centralnie zarządzana aplikacja ochronna typu SIEM, którą mógłbyś niechcący zaalarmować. Prawie na pewno możesz więc kopiować co chcesz bezpośrednio z poziomu Windows. Możesz też wymontować dysk twardy i podłączyć go do innego komputera, albo do [Funkcjonariusza Mobilnego](https://github.com/funkcjonariusz/mobilny/wiki).

# 2. Rozruch z urządzeń USB zablokowany na poziomie BIOS/UEFI + założone hasło BIOS/UEFI

Możesz spróbować otworzyć taki komputer, po czym znaleźć na płycie głównej baterię i ją odłączyć. Niestety na dużej części nowszych komputerów, to zresetuje tylko zegar i niektóre ustawienia podczas, gdy hasła są trzymane w pamięci nieulotnej flash.

Pamiętaj też, że po takim resecie prawdopodobnie nie będziesz w stanie przywrócić wszystkich ustawień do pierwotnej wartości, więc traktuj jego możliwość jako ostatnią szansę. Wcześniej spróbuj wymontować dysk twardy i podłączyć go do innego komputera, albo do [Funkcjonariusza Mobilnego](https://github.com/funkcjonariusz/mobilny/wiki).

# 3. Rozruch z urządzeń USB zablokowany na poziomie procesora

Newer models of Microsoft Surface, that support [secured-core PC](https://www.microsoft.com/en-us/secured-corepc) architecture (eg. model [Surface Pro X for Business](https://www.microsoft.com/en-us/surface/business/surface-pro-x)), are protected against booting anything except pre-installed Windows 10. This mechanism is called Trust Boot.

Another mechanism, called Kernel DMA Protection, protects Windows from connecting M.2 drives (including through USB), that doesn't support DMA Remapping. Such devices won't be started, when connected without logged in user.

<img src="https://niebezpiecznik.pl/wp-content/uploads/2021/06/surgace2.png" width="600">

More technical details [here](https://niebezpiecznik.pl/post/bezpieczenstwo-danych-na-windows-10-urzadzenia-surface/) (in polish language).

Currently we don't offer any solutions for this.

**If you want to donate a working (not necessarily new) Surface Pro X** to allow us to work on some solution or workaround, please [see this page](https://github.com/drivebadger/project/wiki/Sponsoring) for the details.


# 4. USB ports physically disabled or damaged

See [this page](Hardware-problems-(damaged-USB-ports)).


# 5. Windows 10 Home with TPM 2.0 and "drive encryption suspended", unable to obtain the recovery key

See [this page](Hardware-problems-(HP)).
