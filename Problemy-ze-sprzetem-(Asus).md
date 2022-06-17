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

Gdy już skończysz pracę z Funkcjonariuszem, pamiętaj o przywróceniu poprzednich ustawień, co najmniej tych w UEFI - inaczej Windows nie będzie w stanie się uruchomić, a użytkownik zobaczy tylko ekran odzyskiwania z [Bitlockera](Szyfrowanie-dyskow-(Bitlocker)).


## Na laptopie Asus 11. generacji, preinstalowany Windows 10/11 uruchamia się bez żadnych haseł, ale wg Funkcjonariusza dysk jest zaszyfrowany Bitlockerem

Problem jest bardzo podobny, jak w przypadku [laptopów HP](Problemy-ze-sprzetem-(HP)) produkowanych co najmniej od 2019, z tym tylko, że w przypadku sprzętu Asusa nie musisz po drodze usuwać oprogramowania McAfee.

Dodatkowo, Windows 11 Home w trybie "S" synchronizuje klucz odzyskiwania Bitlocker z kontem Microsoft z opóźnieniem. Jest więc bardzo prawdopodobne, że na [stronie z kluczami odzyskiwania](https://account.microsoft.com/devices/recoverykey) nie znajdziesz tego laptopa, jeśli został uruchomiony dość niedawno. Jeśli tak się stanie, musisz pozyskać klucz odzyskiwania bezpośrednio z Windows, z Panelu sterowania - najprościej jest go wydrukować na pseudo-drukarkę "Microsoft Print to PDF":

<img src="https://payload.pl/wp-content/uploads/2022/06/windows-11-print-recovery-key.png" width="550">
