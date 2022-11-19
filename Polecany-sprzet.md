**Funkcjonariusz jest instalowany na pojedynczym urządzeniu klasy USB Storage**:

- pen drivie
- dysku zewnętrznym SSD
- dysku zewnętrznym magnetycznym
- zwykłym dysku SATA podłączonym przez mostek USB

## Pen drive czy dysk zewnętrzny SSD?

Teoretycznie pen drive'y i dyski SSD są zbudowane i działają w ten sam sposób: mają w środku pamięć flash, kontroler zarządzający operacjami na tej pamięci, oraz mostek USB. Gdy jednak przyjrzymy się bliżej:

- dyski SSD używają kompletnie innych rodzajów pamięci, o dużo lepszych parametrach (fizycznie większych, o lepszej tolerancji cieplnej, pozwalających na dużo szybszy zapis, degradujących się o wiele wolniej, zoptymalizowanych do pracy równoległej) - podczas gdy pamięci do pen drive'ów projektowane są pod kątem miniaturyzacji za wszelką cenę
- dyski SSD najczęściej mają kilka osobnych układów pamięci, aby móc zrównoleglać operacje zapisu i spowalniać proces degradacji komórek NAND
- kontroler w dyskach SSD jest również innego rodzaju, dużo silniejszy obliczeniowo, stosujący bardziej złożone algorytmy mapowania fizycznych obszarów pamięci na logiczne, często posiadający dedykowaną pamięć RAM do buforowania operacji zapisu

Dzięki tym różnicom **dyski SSD są wielokrotnie wydajniejsze od pen drive'ów jeśli chodzi o wydajność operacji zapisu oraz trwałość nośnika**.

Z drugiej strony, dyski SSD są droższe, oraz fizycznie nieco większe, a więc trudniejsze do schowania, a w szczególności do podłączenia do komputera w sposób niewidoczny dla osób postronnnych - szczególnie w porównaniu z miniaturowymi pen drive'ami takimi jak SanDisk Ultra Fit lub Samsung Fit Plus, które są mniejsze od samej wtyczki adaptera USB-C, którą widzisz na poniższym zdjęciu.

<img src="https://allegro.stati.pl/AllegroIMG/PRODUCENCI/SANDISK/ExtremePortableSSD/3-akcesoria.jpg" width="500">

<img src="https://static2.multimarkt.pro/pol_pl_Mini-pendrive-USB-Sandisk-Cruzer-Fit-32GB-do-Radia-124897_3.jpg" width="60">

### Obsługa protokołu UASP

UASP (USB Attached SCSI Protocol) to protokół transmisji danych, pozwalający urządzeniom USB Storage na komunikację z komputerem w standardzie SCSI i osiąganie dużo szybszych transferów danych. Protokół ten został wprowadzony jako element standardu USB 3.0, może jednak działać również z urządzeniami podłączonymi do portu USB 2.0 pod warunkiem, że podłączone urządzenie USB go obsługuje, a komputer ma wgrane odpowiednie sterowniki (Windows 8 lub nowszy, dystrybucje Linuxa z jądrem z serii 3.15 lub nowszym).

Więcej o protokole UASP przeczytasz na [Wikipedii](https://en.wikipedia.org/wiki/USB_Attached_SCSI) (po angielsku).

#### Sprawdzenie, czy dysk obsługuje UASP

Z konsoli Linuxa uruchom polecenie `lsusb -t` i rzuć okiem na pole "Driver":

```
Port 3: Dev 9, If 0, Class=Mass Storage, Driver=uas, 5000M          # UASP on USB 3.0
Port 3: Dev 14, If 0, Class=Mass Storage, Driver=uas, 480M          # UASP on USB 2.0
Port 1: Dev 6, If 0, Class=Mass Storage, Driver=usb-storage, 5000M  # no UASP support
```

Następnie uruchom `lsusb` i dopasuj numery `Port` i `Dev` z obu poleceń, aby odczytać nazwę urządzenia USB.

### Dyski magnetyczne

Magnetyczne (klasyczne) dyski twarde nie nadają się do "produkcyjnego" użycia z Funkcjonariuszem z wielu powodów: dużo większy rozmiar i waga, delikatność i podatność na upadki, oraz zbyt mała wydajność - a w przypadku [Funkcjonariusza Mobilnego](Funkcjonariusz-Mobilny) również zbyt duży pobór prądu.

Z drugiej strony, dyski magnetyczne mogą przyjąć dużo większą liczbę cykli zapisu, która w przypadku pen drive'ów i dysków USB prowadziłaby do degradacji nośnika. Dzięki temu dyski magnetyczne mogą być w pewnych sytuacjach dobrym wyborem na potrzeby testów czy rozwoju rozszerzeń funkcjonalnych - gdy chcesz dokładnie testować każdą pojedynczą zmianę w kodzie (niższa wydajność zapisu może wręcz pomagać w diagnozie różnych potencjalnych problemów).

## Rekomendowane modele pen drive'ów

Wszystkie proponowane modele mają relatywnie niewielką trwałość - w zupełności wystarczającą, jeśli będą używane tylko do ataków, natomiast nie nadają się one do częstego używania.

#### SanDisk Ultra Fit, pierwsza generacja:

- dostępne pojemności do 128 GB
- świetna wydajność zapisu na początku (jak na miniaturowy pen drive), ale już po kilkudziesięciu zapisach spada z każdym kolejnym cyklem
- metalowa obudowa
- dyskretny wygląd, łatwy do pomylenia z odbiornikiem Bluetooth itp.
- obecnie trudny do zakupu (zastąpiony przez drugą generację)

<img src="https://encrypted-tbn2.gstatic.com/shopping?q=tbn:ANd9GcRM8ptE9vwE--VHcx2vUSqwO0epPjJ5MHgRCGAaZ7qR3i9pFJ7u&usqp=CAE" width="200">

#### SanDisk Ultra Fit, druga generacja:

- dostępne pojemności do 512 GB
- plastikowa obudowa, dużo mniej trwała
- nieco mniej dyskretny wygląd
- linki do sklepu: [128 GB](https://www.x-kom.pl/p/431127-pendrive-pamiec-usb-sandisk-128gb-ultra-fit-usb-31-130mb-s.html), [256 GB](https://www.x-kom.pl/p/431129-pendrive-pamiec-usb-sandisk-256gb-ultra-fit-usb-31-130mb-s.html), [512 GB](https://www.x-kom.pl/p/592983-pendrive-pamiec-usb-sandisk-512gb-ultra-fit-usb-31-130mb-s.html)

<img src="https://encrypted-tbn0.gstatic.com/shopping?q=tbn:ANd9GcQ5jNcjqWs18VgZuEq9MJ_c0Tt1Yl4zI-gKfqZtjFRqw0NjMS26665u8JFjRUTMeUFXUXdCOv4&usqp=CAE" width="200">

#### Samsung Fit Plus:

- dostępne pojemności do 256 GB
- jeszcze szybszy od SanDisk Ultra Fit, wolniej się degraduje, ale ma skłonność do awarii po kilku miesiącach intensywnego używania
- mniej dyskretny wygląd - pomimo niewielkiego rozmiaru, z bliska jest on stosunkowo łatwo rozpoznawalny jako pen drive
- linki do sklepu: [128 GB](https://www.x-kom.pl/p/568815-pendrive-pamiec-usb-samsung-128gb-fit-plus-gray-400mb-s.html), [256 GB](https://www.x-kom.pl/p/568816-pendrive-pamiec-usb-samsung-256gb-fit-plus-gray-400mb-s.html)

<img src="https://images.samsung.com/is/image/samsung/pl-usb-3-1-flash-drive-fit-plus-muf-256ab-eu-rperspectiveblack-thumb-109059145" width="200">

## Rekomendowane dyski zewnętrzne SSD - modele uniwersalne

Dyski SSD są nieco większe i droższe od pen drive'ów, za to są wielokrotnie wydajniejsze od nich jeśli chodzi o wydajność operacji zapisu oraz trwałość nośnika - można ich używać w codziennej pracy bez obaw o jego degradację.

#### Samsung Portable SSD T5:

- dostępne pojemności do 2 TB
- obsługa UASP
- dostępny w różnych kolorach
- linki do sklepu: [500 GB](https://www.x-kom.pl/p/383634-dysk-zewnetrzny-ssd-samsung-portable-ssd-t5-500gb-usb-32-gen-2-niebieski.html), [1 TB](https://www.x-kom.pl/p/383637-dysk-zewnetrzny-ssd-samsung-portable-ssd-t5-1tb-usb-32-gen-2-czarny.html), [2 TB](https://www.x-kom.pl/p/383639-dysk-zewnetrzny-ssd-samsung-portable-ssd-t5-2tb-usb-32-gen-2-czarny.html)
- **uwaga:** dostępne są też nieco nowsze modele [T7](https://www.x-kom.pl/p/562884-dysk-zewnetrzny-ssd-samsung-portable-ssd-t7-2tb-usb-32-gen-2-szary.html) i [T7 Touch](https://www.x-kom.pl/p/541048-dysk-zewnetrzny-ssd-samsung-portable-ssd-t7-touch-2tb-usb-32-gen-2-czarny.html), w standardzie NVMe - niestety mają one poważny problem z przegrzewaniem się i [nie nadają się](https://macperformanceguide.com/SamsungT7-2TB.html) do użytku z Funkcjonariuszem

<img src="https://images.samsung.com/is/image/samsung/pl-portable-ssd-t5-b2b-mu-pa1t0b-eu-dynamicblack-94614801?$684_547_PNG$" width="300">

<img src="https://img.us.news.samsung.com/us/wp-content/uploads/2019/06/14102533/T5_AllColors_webversion.jpg" width="350">

#### SanDisk Extreme 500 Portable SSD:

- dostępne pojemności do 1 TB
- najbardziej odporny ze wszystkich modeli na trudne warunki atmosferyczne (wodoodporny, kurzuodporny, wzmocniona obudowa)
- obecnie trudny do zakupu (zastąpiony przez poniższą, kolejną generację)

<img src="https://payload.pl/wp-content/uploads/2021/12/SanDisk-Extreme-510.jpg" width="300">

#### SanDisk Extreme Portable SSD, Gen.1:

- dostępne pojemności do 2 TB
- obsługa UASP
- elektronika bardzo podobna do Samsung Portable SSD T5 (zobacz [szczegółowe porównanie](https://www.mbreviews.com/samsung-t5-vs-sandisk-extreme-ssd/))
- lekko wzmocniona obudowa (słabsza od linii SanDisk Extreme 500 Portable SSD, ale mocniejsza od wszystkich modeli Samsung)
- obecnie trudny do zakupu (zastąpiony przez generację NVMe - patrz niżej)
- [przykładowy model](https://www.x-kom.pl/p/417528-dysk-zewnetrzny-ssd-sandisk-extreme-portable-ssd-2tb-usb-32-gen1-granatowy.html) - można go odróżnić od modeli NVMe po deklarowanej maksymalnej prędkości odczytu 550 MB/s

<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSh7Xh_s7U7jB_x2WRe4hxXnMhRICxLTszjug&usqp=CAU" width="300">


## Rekomendowane dyski zewnętrzne SSD - modele NVMe

Poniższe modele dysków są w standardzie NVMe, nie SATA.

Teoretycznie standard NVMe jest kompatybilny wstecz z SATA (przynajmniej odnośnie dysków z mostkiem USB), natomiast jest z nimi kilka problemów:

- wiele starszych płyt głównych (głównie sprzed lat 2014-15, w szczególności w architekturach [Sandy Bridge](https://en.wikipedia.org/wiki/Sandy_Bridge) i starszych) może nie rozpoznawać takich dysków, albo nie do końca prawidłowo z nimi współpracować (np. płyty z kontrolerami USB 3.0 Asmedia 104x i pokrewnymi)
- same dyski NVMe nawet przy niewielkim obciążeniu są o wiele cieplejsze od swoich poprzedników - w przypadku dysków wewnętrznych coraz częściej stosuje się [dedykowane radiatory](https://www.x-kom.pl/g-5/c/232-chlodzenie-dyskow.html), a np. opisywany niżej [model X5 ma radiator wmontowany do obudowy](https://9to5mac.com/2018/09/05/review-samsung-x5-thunderbolt-3-portable-ssd-video/) - natomiast część dysków zewnętrznych zamiast radiatora posiada raczej [mechanizmy spowalniające pracę](https://eclecticlight.co/2021/02/26/how-fast-ssds-slow-to-a-crawl-thermal-throttling/) w przypadku przegrzania (np. [Samsung Portable SSD T7 i T7 Touch](https://macperformanceguide.com/SamsungT7-2TB.html))

Z tego powodu:
- dyski NVMe są polecane jako uzupełnienie przy [atakach na większe firmy](https://github.com/funkcjonariusz/instrukcje/wiki/Planowanie-eksfiltracji-danych-z-wielkiej-firmy), z wieloma komputerami do eksfiltracji, wśród których z pewnością znajdziesz wiele komputerów nowych, w pełni obsługujących standard NVMe
- planując zakup dysku NVMe (nie tylko do użytku z Funkcjonariuszem, ale generalnie do pracy ciągłej) należy zwrócić uwagę, w jaki sposób dany model radzi sobie z problemem temperatury pracy (radiator jak w Samsung X5, droższy typ pamięci jak w SanDisk Extreme PRO Portable SSD V2 - czy po prostu spowalnianie pracy jak w Samsung T7/T7 Touch)

#### SanDisk Extreme PRO Portable SSD V2:

- dostępne pojemności do 4 TB
- najwydajniejszy i zarazem najtrwalszy ze wszystkich dysków (z wyjątkiem modeli Thunderbolt), ale też najdroższy
- dużo lepiej radzi sobie z zapisem ciągłym od poniższego modelu ([szczegóły techniczne](https://www.tomshardware.com/reviews/sandisk-extreme-pro-portable-ssd/2))
- lekko wzmocniona obudowa (mocniejsza od dysków Samsung)
- obudowa odrobinę większa od modeli "nie-PRO" (nie pasuje do starszych futerałów dostępnych na Aliexpress)
- linki do sklepu: [1 TB](https://www.x-kom.pl/p/624979-dysk-zewnetrzny-ssd-sandisk-extreme-pro-portable-ssd-v2-1tb-usb-32-gen-2x2.html), [2 TB](https://www.x-kom.pl/p/624982-dysk-zewnetrzny-ssd-sandisk-extreme-pro-portable-ssd-v2-2tb-usb-32-gen-2x2.html), [4 TB](https://www.x-kom.pl/p/624984-dysk-zewnetrzny-ssd-sandisk-extreme-pro-portable-ssd-v2-4tb-usb-32-gen-2x2.html)

<img src="https://cdn.x-kom.pl/i/setup/images/prod/big/product-new-big,,2022/8/pr_2022_8_1_11_12_30_143_01.jpg" width="250">

#### SanDisk Extreme Portable SSD, Gen.2:

- dostępne pojemności do 4 TB
- lekko wzmocniona obudowa (mocniejsza od dysków Samsung)
- obudowa odrobinę większa od modeli Gen.1, ale mniejsza od PRO i PRO V2 (nie pasuje do starszych futerałów dostępnych na Aliexpress)
- linki do sklepu: [500 GB](https://www.x-kom.pl/p/618561-dysk-zewnetrzny-ssd-sandisk-extreme-portable-ssd-500gb-usb-32-gen2-granatowy.html), [1 TB](https://www.x-kom.pl/p/618564-dysk-zewnetrzny-ssd-sandisk-extreme-portable-ssd-1tb-usb-32-gen2-granatowy.html), [2 TB](https://www.x-kom.pl/p/618565-dysk-zewnetrzny-ssd-sandisk-extreme-portable-ssd-2tb-usb-32-gen2-granatowy.html), [4 TB](https://www.x-kom.pl/p/688530-dysk-zewnetrzny-ssd-sandisk-extreme-portable-ssd-4tb-usb-32-gen2-granatowy.html)

<img src="https://cdn.x-kom.pl/i/setup/images/prod/big/product-new-big,,2021/1/pr_2021_1_4_13_0_56_363_03.jpg" width="250">


## Rekomendowane dyski zewnętrzne SSD - modele Thunderbolt

**Poniższe modele używają interfejsu Thunderbolt 3, nie USB** - współpracują tylko z komputerami Apple, oraz bardzo nielicznymi innymi.

#### Samsung Portable SSD X5 Thunderbolt 3:

- dostępne pojemności do 2 TB
- najwydajniejszy model dostępny w sprzedaży detalicznej
- wzmocniona obudowa ze stopu magnezu, odporna na silne wibracje i upadki (ale nie jest wodoszczelna ani pyłoszczelna)
- linki do sklepu: [500 GB](https://www.x-kom.pl/p/462276-dysk-zewnetrzny-ssd-samsung-portable-ssd-x5-500gb-thunderbolt3-czarno-czerwony.html), [1 TB](https://www.x-kom.pl/p/462277-dysk-zewnetrzny-ssd-samsung-portable-ssd-x5-1tb-thunderbolt3-czarno-czerwony.html), [2 TB](https://www.x-kom.pl/p/462278-dysk-zewnetrzny-ssd-samsung-portable-ssd-x5-2tb-thunderbolt3-czarno-czerwony.html)

<img src="https://images.samsung.com/is/image/samsung/pl-portable-ssd-x5-mu-pb2t0b-eu-dynamicgray-115090430?$684_547_PNG$" width="300">



## Materiały dodatkowe

- [Rekomendowane i odradzane modele SSD](https://payload.pl/pen-drive-czy-ssd/)
- [Poradnik kupowania SSD + różne ciekawe linki](https://ssd.borecraft.com/)
- [Lista wielu modeli dysków SSD wraz z parametrami technicznymi i opiniami](https://docs.google.com/spreadsheets/d/1B27_j9NDPU3cNlj2HKcrfpJKHkOf-Oi1DbuuQva2gT4/edit#gid=0)
- [Na ile niezawodne są dyski SSD? (od BackBlaze)](https://www.backblaze.com/blog/how-reliable-are-ssds/)