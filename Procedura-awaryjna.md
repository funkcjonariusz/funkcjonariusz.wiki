## TODO: translate

## Kwestie prawne

Dla pewności: czy masz tytuł prawny do używania Funkcjonariusza? Zerknij na [tą stronę](https://github.com/funkcjonariusz/projekt/wiki/Kwestie-prawne), **zanim** możesz potrzebować poniższej procedury.

Czasami, nawet jeśli operacja, którą akurat prowadzisz, jest w pełni legalna, istnieją takie lub inne przesłanki, aby ukryć jej szczegóły. Nie wnikamy w to. Za pomocą Funkcjonariusza jest to możliwe, o ile przestrzegasz poniższej procedury i metod zapobiegania.

## Co jeśli zostanę złapany na gorącym uczynku?

1. Przede wszystkim zrób wszystko, co tylko jesteś w stanie, aby **wyłączyć komputer albo odłączyć od niego dysk USB z Funkcjonariuszem**.

Partycja na eksfiltrowane dane na Twoim dysku jest zaszyfrowana, aby chronić te dane przed ewentualnym dostępem przez osoby trzecie - w tym m.in. przed możliwością udowodnienia eksfiltracji danych, szpiegostwa przemysłowego itp. **Bez znajomości hasła nie jest możliwe udowodnienie faktu eksfiltracji danych ani odróżnienie Funkcjonariusza od zwykłego Kali Linuxa.** Da się to udowodnić dopiero jeśli:

- ktoś zna właściwe hasło LUKS (pamiętaj o https://xkcd.com/538/)
- dysk został przechwycony na gorącym uczynku (Funkcjonariusz mógł już zakończyć pracę, ale komputer pozostaje cały czas włączony)
- używasz nieszyfrowanej partycji (jest to niezbędne na niektórych [starych komputerach](https://github.com/drivebadger/drivebadger/wiki/LUKS-performance#list-of-hardware-found-problematic))

2. Pamiętaj, że nadal będziesz musiał sensownie wytłumaczyć, dlaczego próbowałeś uruchamiać [Kali Linuxa](https://github.com/drivebadger/drivebadger/wiki/Kali-Linux) Live na czyimś komputerze bez jego wiedzy i zgody.

## Metody zapobiegania wyciekom haseł

1. Przede wszystkim, **używaj szyfrowania** tam gdzie to tylko możliwe. Nieszyfrowane partycje do obsługi starych komputerów powinny być wyjątkami, zaś regułą powinno być szyfrowanie wszystkiego.

2. Używaj różnych haseł:

- co najmniej dla każdej osoby, której dajesz dostęp do czegokolwiek - a także dla ewentualnych skryptów, w których te hasła zapisujesz na stałe - tak aby w razie czego być w stanie po użytym haśle zidentyfikować źródło wycieku
- najlepiej różnych dla każdego fizycznego dysku (jeśli to zbyt skomplikowane, możesz użyć chociaż schematu, w którym konkretne hasło generowane jest na podstawie nazwy i pojemności dysku, numeru seryjnego itp. - np.: `P0lic3Dr1v3S@msungG0ld`, `P0lic3Dr1v3S@msungR3d`, `P0lic3Dr1v3S@nd1skPr0`)
- pamiętaj, że metoda szyfrowania LUKS obsługuje do 8 równorzędnych slotów na hasła - dzięki temu każdy z operatorów używających tego samego dysku może mieć przypisane inne hasło

3. Używaj **dobrych** haseł: mocnych, ale łatwych do zapamiętania przez człowieka.

4. Dawaj dostęp tylko osobom, którym naprawdę ufasz (zarówno ich właściwym intencjom, jak i ich staranności i dbałości o szczegóły).

5. Do zapisywania haseł używaj menedżera haseł (np. KeePass). Unikaj zapisywania ich na papierze - a jeśli to robisz, nigdy nie zapisuj hasła razem z innymi danymi dostępowymi (np. z loginem).

6. Nie rób [żadnych napisów](https://github.com/drivebadger/fieldmanual/wiki/Planning-the-big-attack#think-about-personal-security-avoid-leaving-traces) na dyskach używanych operacyjnie. Jeśli chcesz je łatwo odróżniać, kup różne modele.

7. Wpisując hasło na klawiaturze upewnij się, że nikt nie patrzy Ci przez ramię.

8. Uważaj na sprzętowe keyloggery USB: jeśli to możliwe, obejrzyj kabel od klawiatury szukając urządzeń wyglądających na nadmiarowe i niekoniecznie potrzebne, np. [udających przejściówki czy przedłużacze](https://niebezpiecznik.pl/post/zlosliwy-kabel-usb-ktory-zmienia-sie-w-klawiature-i-infekuje-twoj-komputer/). Jeśli masz co do nich wątpliwości, spróbuj wypiąć taką klawiaturę i użyć innej - albo przynajmniej podłączyć ją bezpośrednio. Unikaj też [klawiatur bezprzewodowych](https://zaufanatrzeciastrona.pl/post/dowod-na-to-ze-klawiatury-bezprzewodowe-nie-sa-najlepszym-pomyslem/).
