Ta strona opisuje typowe problemy związane z uruchomieniem procesu eksfiltracji danych, dotyczące tylko sprzętu Dell (głównie laptopów i serwerów).

Jeśli masz problem i nie możesz znaleźć tu jego opisu, zajrzyj też do [tego artykułu](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(universal)) (opisuje on problemy uniwersalne, które występują **również** na sprzęcie Dell).


## Dell OptiPlex USFF nie uruchamia się

Niektóre modele komputerów Dell OptiPlex w obudowach USFF (tych najmniejszych, z zewnętrznym zasilaczem; głównie dotyczy to modeli z procesorami Core 2 Duo, np. OptiPlex 780 USFF) mają problem z prawidłowym rozpoznaniem napędów w fazie uruchamiania BIOS, jeśli porty USB są zbyt mocno obciążone zasilaniem podłączonych urządzeń. W efekcie komputer zawiesza się tuż przed uruchomieniem dysków twardych i rozruchem. Problem przestaje występować po odłączeniu nadmiarowych urządzeń USB.

**Możliwe rozwiązania:**

- unikaj podłączania do modeli USFF niepotrzebnych urządzeń USB nie posiadających własnego zasilania (np. lampki, wentylatory, ładowanie power banków i telefonów itp.)
- używaj hubów USB z własnym zasilaniem
- jeśli już musisz coś podłączyć, używaj złącz z tyłu obudowy (te z przodu zdają się być bardziej wrażliwe)
- jeśli powyższe rozwiązania nie wystarczą:
    - przejściowo, przy każdym rozruchu odłączaj wszystkie urządzenia (włącznie z klawiaturą) i podłączaj je ponownie, gdy już system zdoła wystartować
    - docelowo, zanieś ten komputer do serwisu celem wymiany kondensatorów na płycie głównej (a najlepiej rozważ wymianę całej maszyny na nowszą i o wiele wydajniejszą, bo ten problem pojawia się najczęściej po wieloletnim przebiegu)


## Problemy z 32-bitową wersją Kali Linux

Niektóre wersje serwerów Dell PowerEdge z wczesną wersją [UEFI](https://en.wikipedia.org/wiki/Unified_Extensible_Firmware_Interface) (modele z 2013 i wcześniejsze) nie działają prawidłowo 32-bitowej wersji Kali Linuxa.

**Rozwiązanie:** przygotowując się do ataku, wyposaż się w co najmniej 2 dyski z Funkcjonariuszem: wersję 32-bitową i 64-bitową.


## Kali Linux pokazuje czarny ekran i się zawiesza

**Cały ekran jest czarny** i w ogóle nie pokazuje się niebieskie menu takie jak pokazane niżej.

W przypadku sprzętu Della, problem też dotyczy głównie komputerów stacjonarnym z układami graficznymi Radeon, w kombinacji z niektórymi typami monitorów. Zobacz [opis tego problemu](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(universal)#kali-linux-shows-black-screen-instead-of-booting).


## Kali Linux shows black frame on top of boot menu, and hangs during boot

<img src="https://preview.redd.it/nm8ciwu9no941.jpg?width=1024&auto=webp&s=a2de8fab9538a7810f9d9f507242505fcb7db571" width="550">

This error is very commonly confused with the previous one. In this scenario, boot menu is properly displayed - user can even switch between standard view and boot details for each menu entry. However right after trying to boot anything, computer hangs with black frame.

It happens exclusively on 64-bit Dell hardware that supports UEFI.

**Solutions:**

- always have both versions of Drive Badger: 32-bit and 64-bit
- try to enable Legacy boot mode in UEFI configuration (disabling Secure Boot)
- try to combine various boot modes with both 32/64-bit modes - for some hardware models it really helps

Don't forget to restore previous settings after finishing exfiltration.


## Kingston DataTraveler G3/G4 pen drives are not recognized in boot stage by Dell PowerEdge servers

Some Dell PowerEdge servers (at least T- and R- series) don't recognize Kingston DataTraveler G3/G4 pen drives properly - and can't boot from them, even in USB 2.0 mode.

**Solution:** consider using the [recommended USB drives](Polecany-sprzet) (or better, external SSD drives, which have much better write performance).
