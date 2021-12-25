## Na komputerze/laptopie HP z TPM 2.0, preinstalowany Windows 10 uruchamia się bez żadnych haseł, ale wg Funkcjonariusza dysk jest zaszyfrowany Bitlockerem

Nowe modele komputerów HP (co najmniej od 2019), sprzedawane z preinstalowanym systemem Windows 10, mają też domyślnie włączone szyfrowanie dysku twardego w trybie bezhasłowym (klucz do dysku znajduje się w module TPM 2.0). Więc Windows uruchamia się z dysku wewnętrznego bez pytania o hasło, ale już przy próbie uruchomienia innego systemu z dysku zewnętrznego, partycje Windows są zaszyfrowane.


**Rozwiązanie:** zdobądź [klucz odzyskiwania Bitlocker](Szyfrowanie-dyskow-(Bitlocker)) i wgraj go na dysk z Funkcjonariuszem (najlepiej od razu jako [klucz przypisany do konkretnego dysku](Szyfrowanie-dyskow#przechowywanie-kluczy)):

1. Windows 10 Pro - jest na to 5 sposobów (konto Microsoft, wydruk, zapis na lokalny dysk inny niż C:, konto Azure Active Directory, lub lokalne Active Directory), szczegóły znajdziesz w [tym artykule](https://support.microsoft.com/en-us/windows/finding-your-bitlocker-recovery-key-in-windows-10-6b71ad27-0b89-ea08-f143-056f5ab347d6).

2. Windows 10 Home używa nieco uproszczonej wersji Bitlockera z zablokowanymi zaawansowanymi funkcjami i niektórymi ustawieniami, oficjalnie też nie nazywając go Bitlockerem. Wersja ta synchronizuje klucze odzyskiwania tylko z kontem Microsoft (znajdziesz klucz [pod tym adresem](https://account.microsoft.com/devices/recoverykey)) - mechanizm ten jednak wymaga do poprawnego działania, aby pierwsze logowanie na nowo uruchomionym komputerze było wykonane właśnie na konto Microsoft. Jeśli przy pierwszym uruchomieniu pominiesz konfigurację Wi-fi i wybierzesz utworzenie konta lokalnego Windows, synchronizacja klucza odzyskiwania nie będzie działać i nie da się jej naprawić bez ponownego zaszyfrowania dysku (patrz niżej).

### Szczegółowe warunki występowania problemu

- komputer HP z modułem TPM 2.0 i obsługą trybu [Modern Standby](https://docs.microsoft.com/en-us/windows-hardware/design/device-experiences/overview-of-modern-standby-validation) - np. seria tanich laptopów [HP 14s](https://www.x-kom.pl/p/645027-notebook-laptop-141-hp-14s-ryzen-7-4700-16gb-512-win10-ips.html) z procesorami AMD Ryzen
- preinstalowany system Windows 10 Home



- pre-enabled drive encryption (simplified Bitlocker) in passwordless mode (boots without asking for any passwords etc.)
- on first login, Wi-fi skipped and Windows initialized with and offline account
- additional conditions may be needed

In such conditions, drive encryption is still enabled and requires data from TPM to boot. TPM failure or resetting its data from Windows TPM console, effectively destroys the Windows partition.

After logging in for the first time to offline (non-Microsoft) account:
- drive is still encrypted, but encryption is marked as "suspended"
- it is no longer possible to synchronize the recovery password with any Microsoft account
- there are no other option to get the recovery password, or change the user password (print and local save options are disabled)

<img src="https://www.isumsoft.com/images/surface/turn-on-or-off-device-encryption-bitlocker-on-surface/turn-on-device-encryption.png" width="600">

### Solution:

- **decrypt the drive**, by clicking "Turn off" at the above dialog (it will show a red error message, that device encryption is suspended)
- convert your local account to a new/existing Microsoft account (probably logging on to existing Microsoft account would help, but we didn't test it)
- reboot
- uninstall any McAfee software (probably it would be enough to relax the protection level for a while, but again we didn't test it)
- reboot
- go to Control Panel System menu and change both computer hostname and workgroup name (using classic dialog - note there is also a Windows 10 dialog to change the hostname only, without the option to change domain/workgroup - don't use it, instead seek for "advanced" hostname change dialog)
- reboot and wait - Windows should start encrypting the drive
- check [this address for recovery key](https://account.microsoft.com/devices/recoverykey) - it will probably be synchronized under the old hostname

After each reboot, keep the computer working for at least 5 minutes. In fact, drive encryption wasn't "factory-enabled", but is enforced by HP settings - so when you unblock the possible problems, it will turn on again automatically.

**Untested but possible** another solution is to upgrade from Windows Home to Windows Pro, using Windows Store. This should unlock other methods of revealing recovery key, as well as unlock all Bitlocker features and settings.
