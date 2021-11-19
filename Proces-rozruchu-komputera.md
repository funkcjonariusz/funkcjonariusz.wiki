## TL;DR jak długo w praktyce trwa atak na przeciętny komputer?

Na szybkim komputerze (umownie Intel Core i5/i7/i9, AMD Ryzen), oraz przy użyciu jednego z [polecanych dysków zewnętrznych SSD](Polecany-sprzet), podłączonego do portu USB 3.0, z ilością danych typową dla menedżera, pracownika HR, lub pracownika biurowego, **cały atak nie powinien przekroczyć 2 minut**.

Ale na [wolnym komputerze](https://github.com/drivebadger/drivebadger/wiki/LUKS-performance) (Intel Atom, Core 2 Duo, stare modele Celeronów i Pentium, budżetowe AMD itp.), oraz przy większej ilości danych (np. typowej dla programisty), najprawdopodobniej zajmie on ponad godzinę, a w skrajnych przypadkach (np. zastosowanie wolnego pen drive'a zamiast dysku SSD) może się rozciągnąć nawet na wiele godzin.

## Wstęp

Poniższy artykuł wyjaśnia, jak wygląda proces rozruchu (boot) komputera, oraz jak wyliczyć szacunkowy czas eksfiltracji danych z konkretnego komputera na podstawie posiadanych, często mało szczegółowych informacji.

Jak można zdroworozsądkowo przypuszczać, **wydajność procesu eksfiltracji zależy głównie od wydajności procesora w atakowanym komputerze, oraz od wydajności zapisu użytego dysku SSD**. Ale do czasu właściwej eksfiltracji danych należy jeszcze dodać sumaryczny czas różnych opóźnień, wynikających z bardzo różnych przyczyn - w dużej części wynikających z celowych działań producentów komputerów, mających na celu utrudnienie działania narzędzi takich jak Funkcjonariusz. A czas ten zależy w dużej części od sprawności reakcji operatora (zwłaszcza kiedy zajmuje się on kilkoma komputerami jednocześnie).


## Pre-boot non-standard behaviors

For most computer users, [the boot process](https://neosmart.net/wiki/mbr-boot-process/) is a simple thing. This is mostly because most users are using from 1 to 3 computer brands and simply aren't aware of all small but annoying differences in the boot process between brands.

When you work on a single computer, you are used to its strange behaviors, and **you no longer find them strange** - eg.:
- if you use [Lenovo laptop with "Novo Button"](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(Lenovo)#i-cant-get-into-bios-setup-or-boot-menu-on-lenovo-laptop), you probably know, that going go UEFI setup requires just pushing it instead of Power button
- if you use [MSI gaming laptop](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(MSI)#drive-badger-works-very-slow-or-doesnt-start-at-all-being-stuck-at), you probably know, that some USB ports can be used to boot other OS, while others not

All such behaviors are at least "non-standard". In fact, almost all hardware vendors have their own non-standard behaviors. And someone who always used only HP laptops, will have to spend some time, until he finds out, how to enter boot menu on Lenovo Ideapad laptop.

That unfortunately affects also Drive Badger - so **the below table explains the whole boot process, with possible non-standard behaviors - so attack operator no longer needs to be an expert in computer hardware**.

## Phases of the boot process

Id | Phase | Waits for
:--- | :--- | ---
S1 | Shutting down the installed operating system | Windows shuts down services automatically, and asks userspace programs, eg. Outlook, to close itself - now, if you [configured Outlook to purge Deleted items on close](https://superuser.com/questions/573703/how-to-have-outlook-emptying-trash-on-quit-without-asking), it will try to show question dialog (invisible to user at this point), and wait until Windows forces it to close. This can delay the restart by up to 2 minutes.
S2 | ACPI computer restart | Mostly happens without any problems, but [sometimes ACPI fails](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(universal)#my-computer-freezes-just-before-shutdownreboot), especially when Windows Update was in progress of applying updates - just be ready to manually push Power button.
H1 | BIOS/UEFI start, internal tests, starting additional firmware (gigabit ethernet, RAID controller, graphics card, server management card etc.) | 
H2 | Detecting RAID/storage configuration | 
H3 | Detecting DHCP servers / PXE boot by network interface | This can take up to several minutes, if LAN cable is connected, and no DHCP server responds (despite of the reason). Usually you can skip that by pressing Esc, when you see messages about DHCP/PXE.
H4 | Entering boot menu | Shows only if you pressed F9/F11/F12/F10/F8/F2/Del key during previous phases (except [Lenovo](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(Lenovo)), where it is different).
H5 | Boot menu | Shows devices available to boot from. If you don't see your Drive Badger device here, first try to use different USB port (on [MSI](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(MSI))), then go to BIOS/UEFI settings and disable Boot mode to Legacy.
B1 | MBR and loading GRUB menu | You should see the blue graphical Kali Linux screen with a list of boot modes. Sometimes you can get a [black screen](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(universal)#kali-linux-shows-black-screen-instead-of-booting), or text screen with just 1 line starting from `SYSLINUX`. Try changing graphics related settings in BIOS/UEFI.
B2 | GRUB menu | The [blue menu screen](https://github.com/drivebadger/drivebadger/wiki/How-to-start%3F) will wait indefinitely for your action - you need to choose Live USB Encrypted Persistence.
B3 | Configuring initial graphics mode, loading kernel and initrd, booting kernel | After you choose any option, depending on hardware type, either screen will go back to text mode, or a black frame will be opened on top of blue screen. On many [Dell](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(Dell)) computers, the black frame hangs and your only option is to use Power button.
B4 | Waiting for password for LUKS-encrypted persistent partition | As above, you can be asked on top of Kali Linux dragon logo, or in text console. Both ways, it will wait indefinitely for user to enter the password.
B5 | [PBKDF2](https://en.wikipedia.org/wiki/PBKDF2) is calculated on given password | Depending on [chosen hash algorithm, number of iterations](https://github.com/drivebadger/drivebadger/wiki/Installing) and CPU performance, this can take from single seconds to even a few minutes.
B6 | Opening [LUKS persistent partition](https://github.com/drivebadger/drivebadger/wiki/LUKS-performance) | If given password was invalid, skip to "Waiting for password" phase.
B7 | Loading systemd, Kali Linux initial configuration | 
B8 | Starting system services, including detecting hardware by systemd+udevd, system-level DHCP client and Drive Badger (in background-waiting mode) | 
B9 | Starting physical console | Since now, you can use the console to run some disguise, or to show system processes and follow the attack.
A1 | Drive Badger waits 15 seconds in the background | Wait for possible [DHCP network configuration](https://github.com/drivebadger/drivebadger/wiki/Frequently-Asked-Questions-(technical)#why-drive-badger-doesnt-wait-for-full-network-configuration).
A2 | Drive Badger waits another 20 seconds if `Xorg` was started in the meantime (either automatically, or by user) | Let's give the graphical interface additional 20 seconds to load everything smoothly.
A3 | Drive Badger starts processing partition UUID list (**the actual attack begins**) | 
A4 | Attack finishes, when last related task finishes (there is nothing waiting and notifying, you have to check manually) | Physical console still works, you can shutdown the computer or continue working on Kali Linux.


## Attack performance factors

As you see, nearly all the above table is related to events that happen **before** the actual attack:

- some of them can delay the attack (Windows needs to close the background programs, maybe even install updates etc.)
- others will stop the attack permanently, until the operator will react (eg. by entering the password to encrypted persistent partition)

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
