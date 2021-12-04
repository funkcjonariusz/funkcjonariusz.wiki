Schemat szyfrowania LUKS oparty jest na algorytmie AES-256. AES (Advanced Encryption Standard), czy bardziej precyzyjnie Rijndael, został wybrany z uwagi na połączenie oczekiwanego poziomu bezpieczeństwa z bardzo dobrą wydajnością procesów szyfrowania i deszyfrowania - a do tego algorytm ten jest tak zaprojektowany, że relatywnie łatwo jest go zaimplementować sprzętowo. W efekcie od czasu jego wyboru jako standard FIPS-197, powstał cały szereg różnych rozwiązań sprzętowych, włączając w to [rozszerzenie AES-NI](https://www.intel.pl/content/www/pl/pl/architecture-and-technology/advanced-encryption-standard-aes/data-protection-aes-general-technology.html) dla wielu (obecnie [większości](https://www.cyberciti.biz/faq/how-to-find-out-aes-ni-advanced-encryption-enabled-on-linux-system/)) procesorów Intela.

Funkcjonariusz z jednej strony potrafi eksfiltrować dane z [dysków zaszyfrowanych LUKS](Szyfrowanie-dyskow) (oraz trzema innymi popularnymi metodami), z drugiej zaś używa szyfrowania LUKS, aby chronić Twoje dane przed dostępem osób trzecich - a więc pośrednio Ciebie przed[ konsekwencjami utraty nośnika](Procedura-awaryjna).

## LUKS czy brak szyfrowania - porównanie wydajności

Na procesorach wspierających AES-NI, szyfrowanie LUKS będzie powodować większe obciążenie procesora (widoczne szczególnie gdy komputer pracuje w trybie graficznym, albo obsługuje jednocześnie jakieś intensywne obliczeniowo aplikacje), natomiast nie powinno w żaden sposób spowalniać procesów I/O - szczególnie że wąskim gardłem i tak są napędy dyskowe oraz kontrolery SATA.



Just to make sure, we performed some real tests:

- Core 2 Duo E8400, 4GB RAM (standard Dell OptiPlex 780)
- copying from Samsung SSD 850 EVO 500GB
- copying to [Samsung Portable SSD T5](Polecany-sprzet#rekomendowane-dyski-zewnętrzne-ssd---modele-uniwersalne) 1TB USB 3.1, connected to USB 2.0 port (with UASP enabled)
- set of files - as for typical Windows C++ developer:
  - Windows 10 Home
  - Visual Studio with many additional tools
  - Embarcadero RAD Studio
  - total 27GB of data in ~134000 files (after applying rsync exclusions)

Average results (lower time is better):

1. No encryption - 14m 5s.
2. LUKS encryption - 14m 2s. However CPU usage and system load were noticeably bigger.

You can see more interesting benchmarks [here](https://www.phoronix.com/scan.php?page=article&item=ubuntu-1804-encrypt&num=2).

## Problematic hardware

LUKS encryption requires working [crng](https://wiki.archlinux.org/index.php/Random_number_generation) random number generation subsystem. On most hardware, even very old, it works without any problems. However we identified some specific hardware platforms, that prevent crng from running properly: crash the host during boot, or simply allow entropy gathering too late to allow decryption of Kali Linux Persistent partition.

Kali Linux, depending on chosen version and BIOS/UEFI settings, can boot either in graphical or text mode. In general, if it's able to run in graphical mode, it should be also able to properly handle LUKS partition. If it boots in text mode, then you should find similar message somewhere before asking for LUKS password:

`random: crng init done`

On problematic hardware, you will instead see:

`uninitialized urandom read (4 bytes read)`

And then trying to enter password (no matter if valid or not) will always result in similar error:

```
Please unlock disk /dev/sda3:*****************************
There was an error decrypting /dev/sda3 ... Retry (Y/n)
Not enough available memory to open a keyslot.
```

There is no solution for that - to exfiltrate data in such cases you need to use **another drive, with unencrypted persistent partition**.


### List of hardware found problematic:

1. Acer Aspire One D270
2. Asus Eee Box B202
3. Dell OptiPlex FX160 (possibly also FX170)
4. Fit-PC2 by CompuLab
5. HP ThinClient T5740 (affects only older firmware "T5000 series")
