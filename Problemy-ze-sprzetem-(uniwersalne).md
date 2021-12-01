Ta strona opisuje typowe problemy związane z uruchomieniem procesu eksfiltracji danych, dotyczące sprzętu więcej niż jednej marki.

Jeśli masz problem i nie możesz znaleźć tu jego opisu, przejrzyj też strony dotyczące sprzętu [Apple](Problemy-ze-sprzetem-(Apple)), [Dell](Problemy-ze-sprzetem-(Dell)), HP (w tym serwerów HP ProLiant lub laptopów HP Compaq), Lenovo, czy MSI.


## Problemy z szyfrowaniem LUKS

Niektóre (głównie stare, 32-bitowe, z 1 GB RAM lub mniej) komputery nie obsługują [szyfrowania LUKS](https://github.com/drivebadger/drivebadger/wiki/LUKS-performance), m.in.:

- Acer Aspire One D270
- Asus Eee Box B202
- Dell OptiPlex FX160
- Fit-PC2 by CompuLab
- HP ThinClient T5740 (affects only older firmware "T5000 series")

**Rozwiązanie:** takie komputery musisz obsłużyć osobnym dyskiem USB, z nieszyfrowaną partycją z danymi (wystarczy tylko jeden, z wersją 32-bitową). Nie zapomnij zapoznać się z [procedurą awaryjną](Procedura-awaryjna), aby zrozumieć potencjalne konsekwencje braku szyfrowania. **Wszędzie tam, gdzie to tylko możliwe, używaj wersji szyfrowanej.**


## Problemy z rozruchem z portu USB 3.0

Poniższe modele mają port USB 3.0 bez możliwości rozruchu systemu:

- Acer Aspire ES1-131
- Dell PowerEdge T-series, np. T310 (zależnie od wersji UEFI)
- Dell PowerEdge R-series, modele sprzed 2012, np. R710
- HP Microserver G8
- płyty główne w standardzie Sandy Bridge z kontrolerem USB Asmedia 104x (lub podobnym, np.. [Asus P8H67-M PRO](https://www.komputronik.pl/product/119637/asus-p8h67-m-pro-rev-3-0.html))

**Rozwiązanie:** uruchom system z urządzenia podłączonego do portu USB 2.0. Upewnij się, że Twój dysk obsługuje [protokół UASP](Polecany-sprzet#obs%C5%82uga-protoko%C5%82u-uasp), inaczej transfer danych będzie bardzo powolny.


## Komputer zawiesza się tuż przed wyłączeniem/restartem

Działanie funkcji automatycznego wyłączenia lub restartu komputera opiera się na interfejsie ACPI, otrzymującym odpowiednie sygnały od systemu operacyjnego. Funkcja ta może nie zadziałać, gdy:

- system operacyjny nie ma zainstalowanych odpowiednich sterowników (bo najczęściej jest zbyt stary i jeszcze "nie zna" konkretnego sprzętu)
- system operacyjny działa w trybie awaryjnym, z wyłączoną obsługą ACPI (w przypadku Linuxa jest to tryb "acpi=off", często używany w przypadku problemów ze sterownikiem Noveau na laptopach z podwójnym układem graficznych Nvidia+Intel)
- Windows Update właśnie instaluje poprawki, które za chwilę będą wymagać restartu komputera - a nie było restartu od momentu ostatniej aktualiacji sterowników Intela do płyty głównej
- Windows Update zainstalowało właśnie jakąś konkretną poprawkę, która psuje lub wyłącza obsługę ACPI do momentu restartu komputera (dotyczy to głównie bardzo świeżych modeli, dla których producent jest jeszcze w fazie naprawiania błędów)

**Możliwe rozwiązania:**

- jeśli dzieje się tak tylko od czasu do czasu, głównie po instalacji poprawek przez Windows Update, nie jesteś w stanie zrobić nic poza ręcznym wciskaniem przycisku zasilania na obudowie komputera, aby go wyłączyć i włączyć ponownie
- jeśli dzieje się tak za każdym razem, spróbuj w Windows zainstalować najnowszą wersję sterowników Intel Chipset Software and Drivers
- jeśli instalacja nowych sterowników nie pomogła, problem może tkwić w nieprawidłowym działaniu samego sprzętu, albo w źle napisanym sterowniku - możesz to zweryfikować przekładając dysk twardy do innego komputera (z inną płytą główną, kartą graficzną itp.)


## Kali Linux pokazuje czarny ekran i się zawiesza

This is a very common problem, affecting computers with certain graphics cards: **the whole screen is black** and there is no blue boot menu.

**Solution** is hardware-specific:

- try to disable graphics accelerator card in BIOS settings, switching to integrated graphics card
- try to manipulate available graphics modes available in BIOS
- try to enable Intel VT in BIOS (on some Asus/Gigabyte motherboards)
- if this happens on VirtualBox, check if the VM settings are compatible with Kali (it simply re-add it using settings for Ubuntu)
- check if Ctrl+Alt+F2 keyboard combination works on black screen

Don't forget to restore previous settings after finishing exfiltration.


## My LUKS password doesn't work, but I'm 100% sure it's valid

There are 3 common reasons for that:
- password stopped working at some later point? keyboard layout set in OS doesn't match physical keys layout
- for country-specific keyboards with additional keys: physical keys layout doesn't match the generic keyboard layout
- for laptops: "function" mode is enabled

Example keyboard with german physical keys layout:

<img src="https://i.imgur.com/LVl2h7D.jpg" width="450">

**Solutions:**
- check if replacing "Z" and "Y" is enough - it's the most common difference between various keyboard layouts
- replace the current keyboard with standard 101-keys PC USB keyboard
- change your keyboard settings at OS level - use standard US keyboard layout
- on laptops, try to look closer on key descriptions for alternate meanings, and try to enter these keys while holding "function" key (often located between left CTRL and left ALT)
