Komputery z fizycznie uszkodzonymi wszystkimi portami USB trafiają się bardzo rzadko - ale już całkiem realne jest ryzyko natknięcia się na komputer, w którym ktoś celowo te porty odłączył, po prostu odpinając odpowiednie kable od płyty głównej.

Poniższe podpowiedzi powinny pomóc Ci dobrać racjonalny kosztowo zestaw właściwych kabli i przejściówek, które w razie czego pomogą Ci się uporać z takimi przypadkami.


## Porty USB (albo sam rozruch z nich) wyłączone w konfiguracji BIOS/UEFI

Zanim zabierzesz się za otwieranie obudowy komputera, zajrzyj do ustawień BIOS lub UEFI (jeśli nie są [zabezpieczone hasłem](https://www.dell.com/support/kbdoc/pl-pl/000124377/jak-zresetowac-system-bios-lub-cmos-i-wyczyscic-pamiec-nvram-w-komputerach-firmy-dell)), czy przypadkiem porty USB nie został wyłączone programowo.

Coraz więcej producentów komputerów umożliwia całkowite wyłączenie portów USB, albo samo wyłączenie rozruchu z nich, ze względów bezpieczeństwa - właśnie przeciwko takim narzędziom jak Funkcjonariusz, aby utrudnić potencjalną kradzież danych. Niektóre z takich komputerów, laptopy Sony Vaio z kilku ostatnich lat, czy wiele modeli [serwerów HP ProLiant](Problemy-ze-sprzetem-(HP-ProLiant)), posiada 2 osobne ustawienia w konfiguracji BIOS: jedno włączające port USB i drugie zezwalające na rozruch z tego portu.

## Zewnętrzne porty USB są fizycznie uszkodzone lub odłączone

Jeśli rekonfiguracja BIOS nie wystarczyła, czas otworzyć obudowę komputera.

#### Narzędzia

Przygotowując się do realnego ataku, powinieneś zaopatrzyć się w zestaw śrubokrętów precyzyjnych. Jeśli nie zamierzasz otwierać komputerów Apple, nie potrzebujesz nic specjalnego - nie musi to być zestaw ani szczególnie bogaty w końcówki (będziesz potrzebował maksymalnie kilkunastu typowych, obecnych w praktycznie każdym zestawie), ani szczególnie trwały. Ważne, aby był lekki i łatwy w transporcie.

Dla przykładu, autor tych słów używa prostego, chińskiego zestawu, który można w Polsce [kupić za mniej niż 10 zł](https://allegro.pl/oferta/wkretaki-precyzyjne-torx-imbus-srubokrety-31-sztuk-9858039586):

<img src="https://payload.pl/wp-content/uploads/2021/07/wkretaki-precyzyjne.jpg" width="250">

#### Płyta główna

Po otwarciu obudowy i udrożnieniu dostępu do złącz na płycie głównej, szukaj złącz krawędziowych w którymś z 6 formatów:
- męskie, jednostronne, 4-pinowe lub 5-pinowe - pojedynczy port USB 2.0
- męskie, dwustronne, 9-pinowe lub 10-pinowe - podwójny port USB 2.0
- męskie dwustronne, 19-pinowe lub 20-pinowe - podwójny port USB 3.0

<img src="https://whatsnext.pl/wp-content/uploads/2020/01/mniej-znane-zcza-na-pytach-gwnych-9.jpg" width="550">


What you're looking for, are **internal USB goldpin connectors**. Because of 2 main reasons:
- internal USB connectors are often always-enabled regardless of BIOS settings (especially in laptops, to connect internal keyboard)
- if someone intentionally damaged all external USB ports, there is still a chance, that internal ports are untouched





In "proper" connectors:
- last pin on the right side is not connected
- last pin on the left side is blind (doesn't exist, look at the below example)

Unfortunately, some cheap motherboards use 5/10/20-pin connectors instead (with 2 unconnected pins).

<img src="https://payload.pl/wp-content/uploads/2021/07/usb-9-pin.jpg" width="250">

Recommended cables:
- [female 9-pin to male 19-pin](https://www.amazon.co.uk/Female-Motherboard-Adapter-Housing-Converter/dp/B079BLW9MF/ref=psdc_949408031_t1_B08GQQ4WVT)
- [female 19-pin to 2x female USB 3.0](https://www.newegg.com/black-en-lab-10-inch-25cm-usb-cable/p/181-01CY-00002)
- [female 4-pin to 1x female USB 2.0](https://www.bhphotovideo.com/c/product/1060193-REG/hp_em165aa_hp_internal_usb_port.html)


## Internal USB 3.0 ports are partially damaged

From the electric perspective, USB 3.0 is much more complicated than USB 2.0. It is possible, that some signal lines from USB 3.0 are damaged, but port is still able to work in USB 2.0 mode.

In such case, we also recommend this [female 19-pin to male 9-pin](https://www.amazon.co.uk/Diverse-Various-Inline-Adaptor-Cables/dp/B005N4Z65C/ref=psdc_949408031_t3_B079BLW9MF) cable.


## Internal USB ports are completely dead

If internal USB ports also don't work, you have to disconnect internal drive(s) and connect them to another computer:

- to native SATA interface
- to USB, using SATA bridge (from [cheap one](https://cablematic.com/en/products/sata-cable-usb-20-data-and-power-DL031/) to [more advanced model](https://www.x-kom.pl/p/518557-przejsciowka-i-tec-adapter-usb-sata-iii.html), with own power supply, that can handle also 3.5-inch drives)

Unfortunately, moving the drive to another computer won't work with TPM chip (if that drive is encrypted using [Bitlocker](Szyfrowanie-dyskow-(Bitlocker))).
