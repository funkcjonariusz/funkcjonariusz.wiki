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
- męskie, jednostronne, 4-pinowe (lub 5-pinowe) - pojedynczy port USB 2.0
- męskie, dwustronne, 9-pinowe (lub 10-pinowe) - podwójny port USB 2.0
- męskie dwustronne, 19-pinowe (lub 20-pinowe) - podwójny port USB 3.0

W przypadku złącz dwustronnych, szukaj takiego, które w jednym z rogów ma "brakujący" pin. Najczęściej spotykane jest złącze 9-pinowe, pasujące do takiej wtyczki:

<img src="https://payload.pl/wp-content/uploads/2021/07/usb-9-pin.jpg" width="250">

W [tym artykule](https://whatsnext.pl/mniej-znane-zlacza-na-plytach-glownych/#more-305476) znajdziesz zdjęcia przykładowych złącz tego typu - najczęściej będą one zlokalizowane w pobliżu krawędzi płyty, po stronie przeciwległej do procesora.

Od tych złącz powinieneś zacząć - najczęstsze sposoby uszkodzenia portów USB to ich zalanie klejem (żywicą, silikonem itp.), wyłamanie śrubokrętem lub innym narzędziem, albo odłączenie lub przecięcie kabli łączących je z płytą główną. Wszystkie te "zabezpieczenia" można prosto ominąć, dysponując trzema kablami:

- [9 pinów żeńskich - 19 pinów męskich](https://www.amazon.co.uk/Female-Motherboard-Adapter-Housing-Converter/dp/B079BLW9MF/ref=psdc_949408031_t1_B08GQQ4WVT)
- [19 pinów żeńskich - podwójny żeński port USB 3.0](https://www.newegg.com/black-en-lab-10-inch-25cm-usb-cable/p/181-01CY-00002)
- [4 piny żeńskie - pojedynczy żeński port USB 2.0](https://www.bhphotovideo.com/c/product/1060193-REG/hp_em165aa_hp_internal_usb_port.html)


## Wewnęrzne porty USB 3.0 są częściowo uszkodzone

Z elektrycznego punktu widzenia, standard USB 3.0 jest dużo bardziej skomplikowany od USB 2.0, a układy buforujące sygnał bardziej delikatne. Zdarza się (choć rzadko), że niektóre linie sygnałowe od USB 3.0 ulegną uszkodzeniu, ale port nadal jest w stanie działać w trybie kompatybilności z USB 2.0.

W takim przypadku przyda Ci się ten kabel [19 pinów żeńskich - 9 pinów męskich](https://www.amazon.co.uk/Diverse-Various-Inline-Adaptor-Cables/dp/B005N4Z65C/ref=psdc_949408031_t3_B079BLW9MF).


## Wewnętrzne porty USB są całkowicie martwe

Jeśli wszystkie wewnętrzne porty USB nie działają, masz jeszcze kilka opcji:

1. Możesz spróbować przygotować sobie jeden z dysków z Funkcjonariuszem w postaci wewnętrznego dysku SSD (np. [Samsung SATA SSD 870 EVO](https://www.x-kom.pl/p/623727-dysk-ssd-samsung-500gb-25-sata-ssd-870-evo.html)), podłączanego do komputera przez [obudowę zewnętrzną](https://www.x-kom.pl/p/630982-obudowa-dysku-icy-box-obudowa-usb-30-do-25-hdd-ssd.html). Mając taki dysk, spróbuj go wyjąć z tej obudowy i podłączyć bezpośrednio do złącza SATA.

2. Wymontuj z tego komputera dyski twarde i podłącz je go innego komputera:

- natywnie do złącza SATA
- przez USB, za pośrednictwem mostka SATA-USB ([taniego](https://cablematic.com/en/products/sata-cable-usb-20-data-and-power-DL031/) lub [nieco droższego](https://www.x-kom.pl/p/518557-przejsciowka-i-tec-adapter-usb-sata-iii.html), ale lepszego i z własnym zasilaczem, obsługującego również dyski 3.5-calowe)


Unfortunately, moving the drive to another computer won't work with TPM chip (if that drive is encrypted using [Bitlocker](Szyfrowanie-dyskow-(Bitlocker))).
