Funkcjonariusz to platforma do ukrytej eksfiltracji danych - czyli do **kopiowania danych z czyjegoś komputera lub telefonu na Twoje urządzenie USB.** Najczęściej bez wiedzy i/lub zgody właściciela, w dyskretny sposób.

Z przyczyn technicznych, **projekt** Funkcjonariusz jest podzielony na 2 osobne **produkty** - współdzielące ten sam [kod źródłowy](https://github.com/drivebadger/drivebadger), te same [mechanizmy konfiguracyjne](Konfiguracja) i [dodatki](Hooki), ale uruchamiane w inny sposób:

### Funkcjonariusz

Jest [instalowany](Instalacja) na Twoim [dysku USB](Polecany-sprzet) i jest nakładką na [Kali Linuxa](Kali-Linux) (tj. dystrybucję Linuxa służącą do testów bezpieczeństwa IT). Narzędzie to, **po uruchomieniu na komputerze ofiary**, wykrywa [dyski twarde](Komputery-testowe) i inne potencjalne źródła danych, po czym automatycznie zaczyna kopiować z nich dane na Twój dysk USB.

<img src="https://allegro.stati.pl/AllegroIMG/PRODUCENCI/SANDISK/ExtremePortableSSD/3-akcesoria.jpg" width="500">

[Dla Twojego bezpieczeństwa](Procedura-awaryjna), Funkcjonariusz [uruchamia się](Proces-rozruchu-komputera) dopiero po manualnym wyborze trybu "Live USB Persistence" lub "Live USB Encrypted Persistence" w menu startowym Kali Linuxa. W przypadku braku wyboru, uruchomi się standardowy Kali Linux Live, bez dostępu do partycji z eksfiltrowanymi danymi.

<img src="https://www.kali.org/docs/usb/usb-persistence/kali-live-usb-persistence.png" width="400">

### Funkcjonariusz Mobilny

Jest [instalowany](https://github.com/funkcjonariusz/mobilny/wiki/Instalacja) na Twoim [komputerze](https://github.com/funkcjonariusz/mobilny/wiki/Polecany-sprzet) (może to być komputer stacjonarny, laptop, albo nawet Raspberry Pi) i jest nakładką na Debiana, Ubuntu, Raspbiana lub Kali Linuxa. Przygotowany w ten sposób komputer rozpoznaje podłączane:

<img src="https://cdn3.botland.com.pl/49392-pdt_540/obudowa-raspberry-pi-model-3b3b2b-oficjalna-grafitowa.jpg" width="300">

1. [Urządzenia mobilne](https://github.com/funkcjonariusz/mobilny/wiki/Testowane-systemy) (wszystkich marek i modeli, które wymieniają dane z komputerem przez złącze USB, za pośrednictwem protokołów MTP lub PTP):
   - Android - telefony, tablety i inne urządzenia
   - iOS - iPhone, iPad
   - Windows Phone 8/10 (telefony Lumia)
   - Symbian

2. Urządzenia USB klasy Mass Storage:
   - urządzenia mobilne nie wspierające MTP/PTP (np. niektóre starsze telefony)
   - urządzenia mobilne celowo skonfigurowane w trybie MSC (telefony, odtwarzacze MP3, aparaty cyfrowe, kamery itd.)
   - pen drive'y
   - dyski zewnętrzne USB
   - dyski wyjęte z innego komputera (np. z [fizycznie uszkodzonymi lub odciętymi portami USB](Problemy-ze-sprzetem-(popsute-porty-USB))), podłączone przez [mostek USB](https://www.x-kom.pl/p/518557-przejsciowka-i-tec-adapter-usb-sata-iii.html)
   - w tym [dyski zaszyfrowane](Szyfrowanie-dyskow) przy użyciu [Bitlockera](Szyfrowanie-dyskow-(Bitlocker)), [LUKS](Szyfrowanie-dyskow-(LUKS)), [VeraCrypt](Szyfrowanie-dyskow-(VeraCrypt)), czy [Apple FileVault](Szyfrowanie-dyskow-(FileVault)) (a także te same [mechanizmy konfiguracji kluczy](https://github.com/funkcjonariusz/instrukcje/wiki/Konfigurowanie-kluczy-szyfrujacych))

po czym automatycznie zaczyna kopiować z nich dane [na Twój dysk USB albo na wewnętrzną kartę pamięci](https://github.com/funkcjonariusz/mobilny/wiki/Przechowywanie-danych).

Funkcjonariusz Mobilny w przeciwieństwie do Funkcjonariusza nie potrzebuje do uruchomienia ekranu ani klawiatury. Działa bowiem w trybie "headless", a o tym, co się aktualnie dzieje na komputerze, informuje za pomocą [zewnętrznego wyświetlacza](https://github.com/funkcjonariusz/mobilny/wiki/Sygnalizacja-zdarzen) (jednego z wielu modeli, dopasowanego do wybranej obudowy).

<img src="https://m.media-amazon.com/images/I/710Azn2ePJL._AC_SL1024_.jpg" width="300">
