## Nie mogę się dostać do menu rozruchowego ani ustawień UEFI na laptopie Asus 11. generacji

Laptopy Asus 11. generacji i nowsze (np. [Asus x415](https://www.asus.com/pl/Laptops/For-Home/All-series/ASUS-X415/), czy wiele modeli Asus ZenBook wyprodukowanych od roku 2020) ma domyślnie włączoną opcję "Fast boot", która uniemożliwia przejście do menu ustawień podczas startu.

#### Faza 1: wyłączenie "Fast boot" w Windows

Musisz zalogować się do Windows i przejść do Panelu sterowania (na tym etapie będziesz potrzebował uprawnień administratora):

<img src="https://www.partitionwizard.com/images/uploads/articles/2020/07/asus-boot-menu/asus-boot-menu-4.png" width="550">

#### Faza 2: wyłączenie "Fast Boot" i "Secure Boot Control" w UEFI

Uruchom ponownie laptopa, trzymając wciśnięty przycisk Esc. Następnie z menu wybierz ostatnią opcję, aby przejść do ustawień UEFI. Od tego momentu możesz skorzystać z [tej instrukcji](https://www.asus.com/support/FAQ/1013017/), od punktu 3.

Wciśnij F7, aby przejść do trybu Advanced:

<img src="https://payload.pl/wp-content/uploads/2022/06/asus-cd1113a8-c703-4628-805c-3cffb1307654.png" width="550">

Przejdź do zakładki Boot i wyłącz opcję "Fast Boot":

<img src="https://payload.pl/wp-content/uploads/2022/06/asus-68292645-b92d-41eb-a234-12048d00f7a5.png" width="550">

Przejdź do zakładki Security, a następnie na liście grup ustawień kliknij w "Secure Boot":

<img src="https://payload.pl/wp-content/uploads/2022/06/asus-2eab4bc0-b9f9-4a1a-b102-2ffd445c5516.png" width="550">

i wyłącz opcję "Secure Boot Control":

<img src="https://payload.pl/wp-content/uploads/2022/06/asus-6bff42c6-efdc-49e7-82d7-3f8fbcc01e51.png" width="550">

Teraz w zakładce Save & Exit możesz zapisać zmiany.


#### Faza 3: uruchomienie Funkcjonariusza

Uruchom ponownie laptopa, trzymając wciśnięty przycisk Esc. Następnie z menu wybierz swój dysk z Funkcjonariuszem - teraz już prawidłowo powinien wystartować niebieski ekran rozruchowy [Kali Linuxa](Kali-Linux).

#### Faza 4: cofnięcie zmian





After you finished with data exfiltration, you need to revert your changes, at least these in UEFI - otherwise Windows won't start, and will show [Bitlocker](Encryption-support-(Bitlocker)) recovery screen.


## On Asus 11th gen laptop, pre-installed Windows 10/11 boots without any passwords, but Drive Badger sees the drive as Bitlocker-encrypted

This is very similar to problem with post-2019 [HP laptops](Hardware-problems-(HP)), except you don't have to uninstall any McAfee software.

Also, Windows 11 Home in "S" mode delays synchronizing Bitlocker keys with Microsoft account - so if you can't find your recovery key [here](https://account.microsoft.com/devices/recoverykey), then the easiest method of getting it, is to print it, using "Microsoft Print to PDF" printer:

<img src="https://payload.pl/wp-content/uploads/2022/06/windows-11-print-recovery-key.png" width="550">
