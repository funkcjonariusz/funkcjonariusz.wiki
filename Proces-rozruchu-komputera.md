## TL;DR jak długo w praktyce trwa atak na przeciętny komputer?

Na szybkim komputerze (umownie Intel Core i5/i7/i9, AMD Ryzen), oraz przy użyciu jednego z [polecanych dysków zewnętrznych SSD](Polecany-sprzet), podłączonego do portu USB 3.0, z ilością danych typową dla menedżera, pracownika HR, lub pracownika biurowego, **cały atak nie powinien przekroczyć 2 minut**.

Ale na [wolnym komputerze](https://github.com/drivebadger/drivebadger/wiki/LUKS-performance) (Intel Atom, Core 2 Duo, stare modele Celeronów i Pentium, budżetowe AMD itp.), oraz przy większej ilości danych (np. typowej dla programisty), najprawdopodobniej zajmie on ponad godzinę, a w skrajnych przypadkach (np. zastosowanie wolnego pen drive'a zamiast dysku SSD) może się rozciągnąć nawet na wiele godzin.

## Wstęp

Poniższy artykuł wyjaśnia, jak wygląda proces rozruchu (boot) komputera, oraz jak wyliczyć szacunkowy czas eksfiltracji danych z konkretnego komputera na podstawie posiadanych, często mało szczegółowych informacji.

Jak można zdroworozsądkowo przypuszczać, **wydajność procesu eksfiltracji zależy głównie od wydajności procesora w atakowanym komputerze, oraz od wydajności zapisu użytego dysku SSD**. Ale do czasu właściwej eksfiltracji danych należy jeszcze dodać sumaryczny czas różnych opóźnień, wynikających z bardzo różnych przyczyn - w dużej części wynikających z celowych działań producentów komputerów, mających na celu utrudnienie działania narzędzi takich jak Funkcjonariusz. A czas ten zależy w dużej części od sprawności reakcji operatora (zwłaszcza kiedy zajmuje się on kilkoma komputerami jednocześnie).

## Niestandardowe działania poprzedzające rozruch

Dla większości użytkowników komputerów, [właściwy proces rozruchu](https://neosmart.net/wiki/mbr-boot-process/) wydaje się bardzo prosty i jednolity pomiędzy komputerami. Dzieje się tak dlatego, że używają oni komputerów od jednej do trzech marek i często nie są świadomi różnych drobnych, ale utrudniających automatyzację różnic w procesie rozruchu pomiędzy poszczególnymi markami.

Kiedy pracujesz na jednym komputerze, przyzwyczajasz się do jego dziwnych zachowań i **przestajesz je postrzegać jako dziwne** - np.:

- pracując na laptopach [Lenovo z przyciskiem "Novo Button"](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(Lenovo)#i-cant-get-into-bios-setup-or-boot-menu-on-lenovo-laptop), przypuszczalnie uważasz za standard to, że aby wejść do konfiguracji UEFI, należy włączyć laptopa tym właśnie przyciskiem, zamiast Power
- pracując na laptopach [gamingowych MSI](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(MSI)#drive-badger-works-very-slow-or-doesnt-start-at-all-being-stuck-at), przypuszczalnie uważasz za standard to, że można je uruchomić z dysku USB, ale tylko z niektórych portów USB (najczęściej tych po prawej stronie obudowy)
- pracując tylko na laptopach HP, przypuszczalnie spędzisz kilka minut, zanim samodzielnie znajdziesz sposób wejścia do menu rozruchowego (boot menu) na laptopach Lenovo Ideapad

Wszystkie te drobne różnice nie mają zbyt wiele wspólnego ze standardami. Niektóre z tego typu różnic są wynikiem jakichś zaszłości, jednak większość jest działaniem jak najbardziej celowym, aby chronić komputery (i użytkowników) przed złośliwymi działaniami osób trzecich (np. w miejscach publicznych, gdzie teoretycznie komputer pozostaje pod nadzorem, ale w praktyce dość łatwo jest uzyskać do niego wyłączny dostęp na raptem kilka-kilkanaście sekund).

To niestety wpływa również na działanie Funkcjonariusza - **poniższa tabelka wyjaśnia po kolei proces rozruchu wraz z różnymi drobnymi różnicami, na które operator powinien być przygotowany**, dzięki czemu nie musi on mieć wykształcenia ani doświadczenia IT.

## Fazy rozruchu komputera

Id | Faza | Czeka na
:--- | :--- | ---
S1 | Wyłączenie zainstalowanego systemu operacyjnego | Windows wyłącza automatycznie programy działające jako usługi - ale programy działające w tle na koncie zalogowanego użytkownika już tylko prosi o wyłączenie. Jeśli otwarty jest np. [Outlook usuwający maile z serwera przy zamknięciu](https://superuser.com/questions/573703/how-to-have-outlook-emptying-trash-on-quit-without-asking), wówczas taka operacja może opóźnić zamknięcie systemu nawet o 2 minuty, a powód nie zawsze będzie wprost widoczny na ekranie.
S2 | Restart komputera z poziomu ACPI | [Standard ACPI](https://pl.wikipedia.org/wiki/ACPI) obowiązuje jeszcze od lat 90-tych i w większości przypadków działa bez problemów - [zawodzi](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(universal)#my-computer-freezes-just-before-shutdownreboot) najczęściej gdy używany system operacyjny uruchomiony jest z wyłączonym ACPI z uwagi na problemy ze sterownikami, albo gdy Windows Update wyłączy obsługę ACPI w trakcie aplikowania poprawek. Po prostu bądź gotowy w razie czego ręcznie zrestartować komputer.
H1 | Start BIOS/UEFI, testy wewnętrzne, uruchamianie dodatkowego firmware (kart sieciowych, kontrolerów RAID, kart graficznych, interfejsów do zarządzania serwerem itp.) | 
H2 | Wykrywanie konfiguracji RAID/dysków twardych | 
H3 | Wykrywanie serwerów DHCP / rozruchu PXE przez kartę sieciową | To w skrajnych przypadkach może zająć nawet ponad 5 minut, jeśli kabel LAN jest podłączony, ale żaden serwer DHCP nie odpowiada, a w konfiguracji BIOS/UEFI włączone są wszystkie opcje rozruchu sieciowego. Najczęściej możesz to pominąć w kilka sekund, wciskając Esc, gdy tylko zobaczysz komunikaty mówiące o DHCP lub PXE.
H4 | Uruchomienie menu rozruchowego (boot menu) | Pokazuje się tylko po wciśnięciu w trakcie poprzednich faz jednego z klawiszy F9/F11/F12/F10/F8/F2/Del (zależnie od modelu, z wyjątkiem [Lenovo](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(Lenovo)), gdzie należy uruchomić komputer za pomocą przycisku NovoButton, który z reguły umieszczony jest wśród złącz, a nie na klawiaturze).
H5 | Menu rozruchowe | Pokazuje urządzenia, z których można uruchomić komputer. Jeśli nie widzisz na tej liście dysku z Funkcjonariuszem, spróbuj przepiąć go do innego portu USB (szczególnie w laptopach [MSI](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(MSI))), a jeśli to nie wystarczy, wejdź do konfiguracji BIOS/UEFI i ustaw opcję "Boot mode", "Secure boot" lub podobną na "Legacy".
B1 | Załadowanie MBR i menu GRUB | Na tym etapie powinieneś zobaczyć niebieski ekran graficzny Kali Linux z listą możliwych trybów startu (Live, Live failsafe itd.). W niektórych przypadkach zobaczysz tylko [czarny ekran](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(universal)#kali-linux-shows-black-screen-instead-of-booting), pusty albo z pojedynczą linią tekstu zaczynającą się od `SYSLINUX`. W takim przypadku sprawdź konfigurację BIOS/UEFI pod kątem wyłączonych opcji związanych z grafiką.
B2 | Menu GRUB | [Niebieski ekran](https://github.com/drivebadger/drivebadger/wiki/How-to-start%3F) **będzie czekał w nieskończoność na Twój wybór** - na tym etapie musisz wybrać opcję "Live USB Encrypted Persistence". [W razie zagrożenia](Procedura-awaryjna) wybierz domyślną opcję, wówczas uruchomi się zwykły Kali Linux Live, a partycja z eksfiltrowanymi danymi i sam Funkcjonariusz będą całkowicie niewidoczne i niedostępne.
B3 | Konfigurowanie trybu graficznego, załadowanie sterowników, uruchomienie jądra systemu Linux | Niezależnie od wybranej opcji, zacznie się uruchamianie Linuxa (w trybie Live lub instalatora systemu). Zależnie od modelu komputera i ustawień karty graficznej, ekran albo przejdzie do trybu tekstowego, albo na środku niebieskiego ekranu zostanie wyświetlona czarna ramka z konsolą tekstową. Na niektórych komputerach [Dell](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(Dell)), w tym miejscu system się zawiesza i pozostaje tylko wyłączyć komputer przyciskiem zasilania.
B4 | Oczekiwanie na podanie [hasła LUKS](https://github.com/drivebadger/drivebadger/wiki/LUKS-performance) do zaszyfrowanej partycji z danymi | Pytanie o hasło może być wyświetlone albo w trybie tekstowym, albo graficznym, na tle logotypu Kali Linux. W obu przypadkach system **będzie czekał w nieskończoność na podanie hasła**.
B5 | Wyliczenie klucza z podanego hasła za pomocą algorytmu [PBKDF2](https://en.wikipedia.org/wiki/PBKDF2) | Zależnie od [wybranego algorytmu hashującego, liczby iteracji](https://github.com/drivebadger/drivebadger/wiki/Installing) i mocy procesora, może to potrwać od ułamków sekundy (a bardziej realnie od kilku sekund) nawet do kilku minut.
B6 | Otwarcie partycji z danymi | Jeśli hasło LUKS było nieprawidłowe, następuje przeskok do fazy B4 i ponowne pytanie o hasło. W przypadku, gdy partycja z danymi nie jest zaszyfrowana (generalnie [odradzamy takie rozwiązanie](Procedura-awaryjna)), fazy B4 i B5 są pomijane.
B7 | Uruchomienie [systemd](https://www.freedesktop.org/wiki/Software/systemd/), wczytanie konfiguracji usług | 
B8 | Uruchamianie poszczególnych usług przez systemd | W tym uruchomienie udevd i wykrycie obecnego w komputerze sprzętu, uruchomienie klienta DHCP i próba otrzymania adresu IP, oraz uruchomienie Funkcjonariusza.
B9 | Uruchomienie lokalnej konsoli | Od tego momentu masz dostęp do konsoli bez podawania hasła, jako użytkownik nieuprzywilejowany `kali`, oraz możliwość przełączenia się na roota (`sudo su -`). Możesz np. uruchomić jakiś program maskujący przed osobami trzecimi to, co dzieje się w tle.
A1 | Funkcjonariusz w tle [odlicza 15 lub 25 sekund](https://github.com/drivebadger/drivebadger/blob/master/internal/kali/delay.sh) | Czeka na potencjalną [konfigurację sieci przez DHCP](https://github.com/drivebadger/drivebadger/wiki/Frequently-Asked-Questions-(technical)#why-drive-badger-doesnt-wait-for-full-network-configuration).
A2 | Jeśli został uruchomiony tryb graficzny (proces `Xorg`), Funkcjonariusz czeka jeszcze 20 sekund | Dodatkowe 20 sekund daje systemowi czas na gładkie załadowanie elementów trybu graficznego, aby potencjalne osoby trzecie nie zobaczyły spowolnienia, jakie wywoła start rsync.
A3 | Funkcjonariusz zaczyna przetwarzać kolejne partycje | Zaczyna się właściwy atak.
A4 | Atak się kończy, kiedy ostatni z uruchomionych w tle skryptów kończy pracę | Konsola cały czas działa, komputer nie wyłączy się automatycznie - możesz spokojnie dokończyć to, co "oficjalnie" robiłeś. Pamiętaj, aby na koniec wyłączyć komputer.

## Czynniki wpływające na wydajność ataku

Jak widać, większość zdarzeń opisanych w powyższej tabeli ma miejsce **przed** właściwym atakiem i:

- część z nich może go spowolnić (np. oczekiwanie Windows na zamknięcie Outlooka, który próbuje zsynchronizować usunięte maile z serwerem)
- część może go całkowicie zatrzymać do momentu reakcji operatora (np. pytanie o hasło do zaszyfrowanej partycji z danymi)

Dodatkowo, zależnie od konkretnego sprzętu, dostęp do menu rozruchowego może być prostszy lub trudniejszy. Jeśli masz szczęście, przejdziesz przez cały proces rozruchu dosłownie w kilkanaście sekund. Jeśli nie - w skrajnych przypadkach możesz spędzić nawet godziny próbując uruchomić sprzęt sprawiający dziwne problemy (w pewnych sytuacjach alternatywą może być wymontowanie z problematycznego komputera dysków twardych i tymczasowe podłączenie ich do innego komputera, lub do [Funkcjonariusza Mobilnego](https://github.com/funkcjonariusz/mobilny/wiki)).


Also, various hardware can be easier or harder to get into boot menu and run Drive Badger. If you're lucky enough and your victim will have the easy hardware, you will go through the boot process literally in seconds. Otherwise, you can spend even hours fighting strange problems with certain hardware.

However **on most hardware, booting Drive Badger should not exceed 15 minutes** (between shutting down Windows and starting services on Kali Linux) per computer, and this time should drastically decrease with each computer of the same brand and similar model.

The other performance factors of the attack are much more linear:

- fast vs slow computer (in general)
- [USB 3.0 vs 2.0 port](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(universal)#problems-with-booting-from-usb-30-port)
- [external SSD drive vs slower pen drive](Polecany-sprzet)
- amount of local data to exfiltrate
- are there any network shares available to exfiltrate?


## Phases of the actual attack

Drive Badger was written to be readable and easy to understand in the first place:

- it was written almost entirely in Unix Shell
- the whole main logic is just ~120 lines in 1 script: [`internal/kali/main.sh`](https://github.com/drivebadger/drivebadger/blob/master/internal/kali/main.sh)
- all operations called from this script are moved to separate scripts, which wrap all possible complications

### How exactly it works:

1. Drive Badger recognizes, where to save the exfiltrated data, and which drives/partitions to skip.

2. It gets the list of partition UUIDs (from `/dev/disk/by-uuid` directory - so it relies entirely on work done by `systemd`+`udev`).

3. Each partition is:

- [decrypted](Szyfrowanie-dyskow) (if needed and if the proper key is found)
- mounted
- [processed by hooks](Hooki)
- exfiltrated using `rsync` program with a set of [exclusion rules](https://github.com/drivebadger/drivebadger/wiki/Configuration-repositories)

4. In a second pass, Drive Badger looks for partitions without UUID: unformatted or possibly encrypted by Bitlocker. Such partitions are processed like UUID-ones, just in another stage.

### Differences between `rsync` and hooks:

- `rsync` works synchronically, copying one partition at a time
- hooks are also executed synchronically, just before `rsync` for each partition, but are expected to create additional tasks in the background (that will work parallel to `rsync`)


## Most time-consuming phases

- decrypting [LUKS password to persistent partition](https://github.com/drivebadger/drivebadger/wiki/LUKS-performance)
- scanning encrypted partitions for a valid key (especially for [LUKS](Szyfrowanie-dyskow-(LUKS))) - the more possible keys are loaded, the longer they will be scanned
- `rsync` from local drives/partitions
- `rsync`/`wget` from network shares / FTP
