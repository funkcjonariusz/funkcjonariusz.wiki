## Nie mogę się dostać do menu rozruchowego ani ustawień UEFI na laptopie Asus 11. generacji

Laptopy Asus 11. generacji i nowsze (np. [Asus x415](https://www.asus.com/pl/Laptops/For-Home/All-series/ASUS-X415/), czy wiele modeli Asus ZenBook wyprodukowanych od roku 2020) ma domyślnie włączoną opcję "Fast boot", która uniemożliwia przejście do menu ustawień podczas startu.

#### Faza 1: wyłączenie "Fast boot" w Windows

Musisz zalogować się do Windows i przejść do Panelu sterowania (na tym etapie będziesz potrzebował uprawnień administratora):

<img src="https://www.partitionwizard.com/images/uploads/articles/2020/07/asus-boot-menu/asus-boot-menu-4.png" width="550">




#### Stage 2: disabling Fast Boot and Secure Boot Control in UEFI

Reboot your laptop, while pressing Esc during start. You will get into UEFI - from this point, you need to follow [this manual](https://www.asus.com/support/FAQ/1013017/) from point 3:

Press F7 to switch to Advanced mode:

<img src="https://payload.pl/wp-content/uploads/2022/06/asus-cd1113a8-c703-4628-805c-3cffb1307654.png" width="550">

Go to Boot tab and disable Fast Boot option:

<img src="https://payload.pl/wp-content/uploads/2022/06/asus-68292645-b92d-41eb-a234-12048d00f7a5.png" width="550">

Go to Security tab, find Secure Boot options group at the bottom, click it:

<img src="https://payload.pl/wp-content/uploads/2022/06/asus-2eab4bc0-b9f9-4a1a-b102-2ffd445c5516.png" width="550">

and disable Secure Boot Control option:

<img src="https://payload.pl/wp-content/uploads/2022/06/asus-6bff42c6-efdc-49e7-82d7-3f8fbcc01e51.png" width="550">

Now go to Save & Exit tab and confirm saving changes.


#### Stage 3: booting Drive Badger

Reboot your laptop, while pressing Esc during start. Now, in the startup screen, you can choose your Drive Badger USB drive and it should boot properly.

#### Stage 4: reverting changes

After you finished with data exfiltration, you need to revert your changes, at least these in UEFI - otherwise Windows won't start, and will show [Bitlocker](Encryption-support-(Bitlocker)) recovery screen.


## On Asus 11th gen laptop, pre-installed Windows 10/11 boots without any passwords, but Drive Badger sees the drive as Bitlocker-encrypted

This is very similar to problem with post-2019 [HP laptops](Hardware-problems-(HP)), except you don't have to uninstall any McAfee software.

Also, Windows 11 Home in "S" mode delays synchronizing Bitlocker keys with Microsoft account - so if you can't find your recovery key [here](https://account.microsoft.com/devices/recoverykey), then the easiest method of getting it, is to print it, using "Microsoft Print to PDF" printer:

<img src="https://payload.pl/wp-content/uploads/2022/06/windows-11-print-recovery-key.png" width="550">
