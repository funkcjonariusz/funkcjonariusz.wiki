Z przyczyn technicznych, **projekt** Funkcjonariusz jest podzielony na 2 osobne **produkty** - współdzielące ten sam [kod źródłowy](https://github.com/drivebadger/drivebadger), te same [mechanizmy konfiguracyjne](Konfiguracja) i [dodatki](Hooki), ale uruchamiane w inny sposób:

#### Funkcjonariusz

Jest [instalowany](Instalacja) na Twoim [dysku USB](Polecany-sprzet) i jest nakładką na [Kali Linuxa](Kali-Linux) (tj. dystrybucję Linuxa służącą do testów bezpieczeństwa IT). Narzędzie to, **po uruchomieniu na komputerze ofiary**, wykrywa [dyski twarde](Komputery-testowe) i inne potencjalne źródła danych, po czym automatycznie zaczyna kopiować z nich dane na Twój dysk USB.

[Dla Twojego bezpieczeństwa](Procedura-awaryjna), Funkcjonariusz [uruchamia się](Proces-rozruchu-komputera) dopiero po manualnym wyborze trybu "Live USB Persistence" lub "Live USB Encrypted Persistence" w menu startowym Kali Linuxa. W przypadku braku wyboru, uruchomi się standardowy Kali Linux Live, bez dostępu do partycji z eksfiltrowanymi danymi.

<img src="https://www.kali.org/docs/usb/usb-persistence/kali-live-usb-persistence.png" width="550">

#### Funkcjonariusz Mobilny

Jest [instalowany](https://github.com/funkcjonariusz/mobilny/wiki/Instalacja) na Twoim [komputerze](https://github.com/funkcjonariusz/mobilny/wiki/Polecany-sprzet) (może to być komputer stacjonarny, laptop, albo nawet Raspberry Pi) i jest nakładką na Debiana, Ubuntu lub Raspbiana. Przygotowany w ten sposób komputer rozpoznaje podłączane [urządzenia mobilne](https://github.com/funkcjonariusz/mobilny/wiki/Testowane-systemy) (Android, iPhone i inne), aparaty cyfrowe, oraz dyski USB - po czym automatycznie zaczyna kopiować z nich dane [na Twój dysk USB albo na wewnętrzną kartę pamięci](https://github.com/funkcjonariusz/mobilny/wiki/Przechowywanie-danych).

Funkcjonariusz Mobilny w przeciwieństwie do Funkcjonariusza nie potrzebuje do uruchomienia ekranu ani klawiatury. Działa bowiem w trybie "headless", a o tym, co się aktualnie dzieje na komputerze, informuje za pomocą [zewnętrznego wyświetlacza](https://github.com/funkcjonariusz/mobilny/wiki/Sygnalizacja-zdarzen).

<img src="https://m.media-amazon.com/images/I/710Azn2ePJL._AC_SL1024_.jpg" width="300">
