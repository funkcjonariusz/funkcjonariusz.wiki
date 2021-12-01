# Faza 1: wybór odpowiedniego urządzenia USB

Na [tej stronie](Polecany-sprzet) znajdziesz listę polecanego sprzętu:

- pen drive'ów, których największą zaletą jest minimalny rozmiar i niepozorny wygląd, przypominający odbiornik od myszki bezprzewodowej
- dysków zewnętrznych USB - dużo wydajniejszych i zarazem trwalszych, ale nieco większych i łatwo widocznych
- dysków zewnętrznych NVMe i Thunderbolt - najbardziej wydajnych, ale dedykowanych tylko do niewielu komputerów (np. Apple)

Zacznij od wyboru (i zakupu) urządzenia najlepiej spełniającego Twoje indywidualne wymagania.


# Faza 2: instalacja Kali Linuxa

1. [Ściągnij](https://www.kali.org/downloads/) obraz Kali Linuxa Live w wersji dla [wybranej architektury sprzętowej](Pytania-techniczne#powinienem-wybra%C4%87-32-bitow%C4%85-czy-64-bitow%C4%85-wersj%C4%99-kali-linuxa).

2. Zapisz ściągnięty obraz ISO na urządzeniu USB. Możesz użyć do tego jednego z [wielu programów](https://pl.tipard.com/resource/burn-iso-to-usb.html) dla Windows - a na Linuksie musisz użyć mniej więcej takiego polecenia:

`dd if=kali-linux-2021.1-live-amd64.iso of=/dev/sdb status=progress`

gdzie `/dev/sdb` to identyfikator dysku, na który nagrywasz obraz.

3. Zapisany obraz zawiera dwie partycje. Teraz musisz ręcznie utworzyć trzecią (najlepiej [szyfrowaną](https://github.com/drivebadger/drivebadger/wiki/LUKS-performance)):

- jeśli używasz Windows, uruchom komputer ze świeżo przygotowanego dysku w trybie Kali Linux Live (pierwsza opcja w menu)
- jeśli używasz Linuxa, możesz to zrobić bezpośrednio ze swojego normalnego systemu

[Dokładną instrukcję znajdziesz tutaj](https://www.kali.org/docs/usb/usb-persistence/) - szczegóły różnią się w zależności od tego, czy tworzysz partycję szyfrowaną, czy też nie.

### Dobra rada

Warto zmodyfikować domyślne parametry programu `cryptsetup` tak, aby uniemożliwić złamanie hasła metodą brute-force. W tym celu rozważ dodanie kilku dodatkowych parametrów do polecenia, które znajdziesz w powyższej instrukcji:

`cryptsetup --cipher aes-xts-plain64 --key-size 512 --hash sha512 --iter-time 5000 --debug --verify-passphrase luksFormat /dev/sdb3`

# Faza 3: instalacja Funkcjonariusza

1. Uruchom komputer z nowo przygotowanego dysku w trybie "persistent" lub "encrypted persistent". Upewnij się, że masz połączenie z Internetem (podłącz kabel lub skonfiguruj sieć Wi-fi), po czym otwórz terminal tekstowy i wykonaj `sudo su -` aby przełączyć się na roota. Będąc już rootem, wykonaj kolejno:

```
apt update
apt install git
git clone https://github.com/drivebadger/drivebadger /opt/drivebadger
git clone https://github.com/drivebadger/compat /opt/drivebadger/external/compat
git clone https://github.com/drivebadger/ext-veracrypt /opt/drivebadger/external/ext-veracrypt
```

(dlaczego [Drive Badger](https://github.com/funkcjonariusz/projekt/wiki/Pytania#funkcjonariusz-vs-drive-badger)?)


2. Powyższe 3 repozytoria to wersja minimum - wystarczająca, aby uruchomić proces eksfiltracji danych, ale nie będzie on działał optymalnie. Do powyższego zestawu musisz jeszcze dorzucić [repozytoria konfiguracyjne](Konfiguracja) i [hooki](Hooki) - klonując je do katalogów odpowiednio `/opt/drivebadger/config` i `/opt/drivebadger/hooks`:

- to dotyczy również Twoich dodatkowych repozytoriów (spoza przestrzeni nazw [github.com/drivebadger](https://github.com/drivebadger)
- możesz używać również repozytoriów prywatnych - [tutaj](Konfiguracja#instalacja-repozytorium-prywatnego) masz instrukcję ich instalacji i późniejszej aktualizacji
- możesz też używać repozytoriów SVN - skrypt `/opt/drivebadger/update.sh` również je rozpoznaje i aktualizuje
- możesz też ręcznie (albo własnymi skryptami) tworzyć podkatalogi wewnątrz `/opt/drivebadger/config` i `/opt/drivebadger/hooks` - jesteś wówczas odpowiedzialny za zarządzanie zawartością tych podkatalogów


3. Make sure that you cloned everything that you want to use (see our below script as checklist). So far, you can safely reboot Kali Linux, how many times you need.

4. Open the terminal, execute `sudo su -` to become root, and execute:

`cd /opt/drivebadger/setup/2020.3 && ./install.sh`

This will:

- "arm" your USB device by setting `/etc/rc.drivebadger` script to be run on each boot (even on your own computer, so don't execute this prematurely)
- enable ssh server to also run automatically after each boot (default password is `kali`)
- disable graphical mode (operator still can start it manually by running `startx` after boot)

If you don't want to disable graphical mode, execute in the same terminal:

`systemctl set-default graphical.target`


# Skrypt

Below, it's the full installation script, that you should run on your Kali Linux terminal:

```
sudo su -

# now you should become root

apt update
apt install git

git clone https://github.com/drivebadger/drivebadger /opt/drivebadger
git clone https://github.com/drivebadger/hook-wcxftp /opt/drivebadger/hooks/hook-wcxftp
git clone https://github.com/drivebadger/hook-fstab /opt/drivebadger/hooks/hook-fstab
git clone https://github.com/drivebadger/exclude-windows /opt/drivebadger/config/exclude-windows
git clone https://github.com/drivebadger/exclude-macos /opt/drivebadger/config/exclude-macos
git clone https://github.com/drivebadger/exclude-linux /opt/drivebadger/config/exclude-linux
git clone https://github.com/drivebadger/exclude-antivirus /opt/drivebadger/config/exclude-antivirus
git clone https://github.com/drivebadger/exclude-software /opt/drivebadger/config/exclude-software
git clone https://github.com/drivebadger/exclude-devel /opt/drivebadger/config/exclude-devel
git clone https://github.com/drivebadger/exclude-user /opt/drivebadger/config/exclude-user
git clone https://github.com/drivebadger/exclude-erp /opt/drivebadger/config/exclude-erp
git clone https://github.com/drivebadger/compat /opt/drivebadger/external/compat
git clone https://github.com/drivebadger/ext-veracrypt /opt/drivebadger/external/ext-veracrypt

# make sure that these are all repositories you need, and then continue...

cd /opt/drivebadger/setup/2020.3 && ./install.sh
```
