Jednym z najważniejszych celów dla Funkcjonariusza jest kompatybilność z możliwie szerokim spektrum różnego sprzętu komputerowego:

- pochodzącego od różnych producentów, z różnych linii produktowych
- niezależnie od typu procesora (32 vs 64 bity)
- niezależnie od wersji BIOS lub UEFI
- bardzo starego
- możliwie nowego


## Przetestowane komputery

Funkcjonariusz został przetestowany na następującym sprzęcie:

| Typ     | Model   | CPU           | Komentarze |
| ------- | ------- | ------------- | ---------- |
| laptop  | Acer Aspire ES1-131 | Pentium N3700 |  |
|  | Acer Aspire One D270 | Atom N2600 | [nie działa LUKS](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(universal)#problems-with-luks-encryption) |
|  | Dell Inspiron 1545 | Pentium T4400 |  |
|  | Dell Latitude 5400 | Core i7-8665U |  |
|  | Fujitsu LifeBook A512 | Core i3-3110M |  |
|  | HP Compaq 8510p | Core 2 Duo T7700 | [uruchamia się tylko wersja 32-bitowa](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(HP-Compaq)#kali-linux-hangs-in-boot-menu-after-choosing-option) |
|  | HP 14s-fq0xxx | AMD Ryzen 7 4700U | [potencjalny problem z Windows Home](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(HP)) |
|  | Intel Classmate PC | Atom N450 |  |
|  | Lenovo V14-IIL | Core i5-1035G1 |  |
|  | Lenovo Z50-70 | Core i5-4210U |  |
|  | MSI Apache Pro GE62 | Core i7-6700HQ |  |
|  | MSI GF63 Thin 10SC | Core i5-10300H |  |
|  | MSI Leopard GL75 10SCXR | Core i7-10750H |  |
|  | MSI Omen GL75 9SC | Core i7-9750H | [niektóre porty USB nie pozwalają na rozruch](https://github.com/drivebadger/drivebadger/wiki/Hardware-test-log#msi-omen-gl75-9sc-core-i7-9750h) |
| convertible | Lenovo IdeaPad MIIX 300-10IBY | Atom Z3735F | |
| cienki klient | Asus Eee Box B202 | Atom N270 | [nie działa LUKS](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(universal)#problems-with-luks-encryption) |
|  | Dell OptiPlex FX160 | Atom 230 | [nie działa LUKS](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(universal)#problems-with-luks-encryption) |
|  | Fit-PC2 by CompuLab | Atom Z530 | [nie działa LUKS](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(universal)#problems-with-luks-encryption), [inne problemy](https://github.com/drivebadger/drivebadger/wiki/Hardware-test-log) |
|  | HP ThinClient T510 | VIA Eden X2 |  |
|  | HP ThinClient T5740 | Atom N280 | firmware "T5000 series", [nie działa LUKS](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(universal)#problems-with-luks-encryption) |
|  | HP ThinClient T5740e | Atom N280 |  |
| desktop computer | Dell OptiPlex 780 | Core 2 Duo E8400 |  |
|  | Dell OptiPlex 7010 | Core i3-3220 |  |
|  | Dell OptiPlex 7070 | Core i7-9700 |  |
|  | Dell OptiPlex 9010 | Core i7-3770 |  |
|  | Mac Mini A1347 | Core i5-3210M |  |
| mały serwer | HP Microserver G8 | Celeron G1610T |  |
|  | HP Microserver G10 | AMD Opteron X3421 APU |  |
|  | HP Microserver G10+ | Xeon E-2224 |  |
| serwer | Dell PowerEdge R710 | Xeon E5504 | LSI MegaRAID SAS 1078; [brak USB 3.0](https://github.com/drivebadger/drivebadger/wiki/Hardware-test-log#dell-poweredge-r710-server-2009-model-xeon-e5504-lsi-megaraid-sas-1078) |
|  | HP ProLiant ML110 G7 | Xeon E3 | HP Smart Array P410 RAID |
|  | Supermicro X9SCL | Xeon E3-1220 V2 | |

Większość sprzętu z powyższej listy to nasz własny sprzęt, zakupiony z prywatnych oszczędności albo podarowany - na takim sprzęcie prowadzimy regularne retesty.

Niektóre komputery należały do klientów naszej firmy i [zostały jednorazowo przetestowane](https://github.com/drivebadger/drivebadger/wiki/Hardware-test-log) pod kątem kompatybilności z [Kali Linuxem](Kali-Linux) w ramach realizacji usług.

Jeśli szukasz listy kompatybilnych systemów operacyjnych, zajrzyj na [tą stronę](Testowane-systemy-operacyjne).
