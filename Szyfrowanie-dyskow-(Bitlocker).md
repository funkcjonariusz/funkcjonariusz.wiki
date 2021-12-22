Funkcjonariusz jest w stanie automatycznie wykryć i odszyfrować w locie partycje zaszyfrowane Bitlockerem, pod warunkiem że dysponujesz **kluczem odzyskiwania**, albo na dysku jest akurat zapisany [klucz jawny](https://sekurak.pl/jak-dostac-sie-do-danych-zabezpieczonych-bitlockerem-zrob-sobie-aktualizacje-systemowa/) (pozostawiony przez Windows Update).

Nie są obsługiwane pozostałe typy kluczy: PIN, hasło użytkownika, pliki FVEK/VMK, oraz interakcja z modułem TPM (nie da się ich w całości zautomatyzować).


## Jak skonfigurować klucze odzyskiwania?

Zobacz repozytorium [keys-bitlocker-demo](https://github.com/drivebadger/keys-bitlocker-demo). Zawiera ono przykładowy plik `bitlocker.keys`.

Możesz stworzyć wiele takich repozytoriów - np. dzieląc wszystkie posiadane klucze wg działów atakowanej firmy (albo wg dowolnego innego kryterium). Każde takie repozytorium powinno:

- być sklonowane na Twój dysk jako katalog `/opt/drivebadger/config/keys-bitlocker-twojanazwa`
- zawierać plik `bitlocker.keys` z odpowiednią zawartością (patrz niżej)

Lokalny katalog `/opt/drivebadger/config/keys-bitlocker-twojanazwa` tak naprawdę nie musi zawierać podkatalogu `.git`, ani być kopią repozytorium - równie dobrze może to być ręcznie wgrany katalog, który będziesz aktualizował w inny sposób. Natomiast jeśli będzie to kopia repozytorium, będziesz mógł wszystkie takie katalogi aktualizować jednym skryptem: `/opt/drivebadger/update.sh`.


## Posiadasz więcej informacji o tych kluczach?

Jeśli udało Ci się wejść w posiadanie kluczy odzyskiwania sparowanych bezpośrednio z numerami seryjnymi dysków twardych, możesz takie klucze zapisać w katalogu ["keys directory"](Szyfrowanie-dyskow#przechowywanie-kluczy) - zwróć uwagę, że katalog ten różni się dla [Funkcjonariusza](https://github.com/drivebadger/drivebadger/blob/master/internal/kali/get-keys-directory.sh) i [Funkcjonariusza Mobilnego](https://github.com/drivebadger/drivebadger/blob/master/internal/mobile/get-keys-directory.sh).

Jeśli posiadasz dodatkowe informacje o kluczach, pozwalające je jakoś podzielić operacyjnie (np. na budynki, piętra, działy firmy, specjalności pracowników), ale nie pozwalające na powiązanie ich bezpośrednio z dyskami twardymi, wówczas możesz spróbować:

- podzielić je na osobne repozytoria (tak jak jesteś w stanie)
- poszczególne repozytoria wgrać na [wiele różnych dysków](https://github.com/funkcjonariusz/instrukcje/wiki/Konfigurowanie-kluczy-szyfrujacych), zgodnie z [planem ataku na firmę](https://github.com/funkcjonariusz/instrukcje/wiki/Planowanie-eksfiltracji-danych-z-wielkiej-firmy)


## Format pliku `bitlocker.keys`

Plik `bitlocker.keys` może zawierać:

- klucze odzyskiwania Bitlocker (każdy w osobnej linii)
- komentarze (linie zaczynające się od `#`, bez żadnych spacji na początku)
- puste linie

Przykładowy plik `bitlocker.keys`:

```
# moj laptop 1
123456-123456-123456-123456-123456-123456-123456-123456

# moj laptop 2
987654-321987-987654-321987-987654-321987-987654-321987
```

## Jak działa dopasowywanie kluczy do zaszyfrowanych partycji?

W przeciwieństwie do szyfrowania [LUKS](Szyfrowanie-dyskow-(LUKS)), partycje zaszyfrowane Bitlockerem nie są wykrywane przez `systemd`/`udevd` i tym samym nie mają przydzielonego UUID. Dlatego też są one [wykrywane i eksfiltrowane w drugiej kolejności](Proces-rozruchu-komputera#kroki).

Mechanizm dopasowujący klucze działa następująco:

- skrypt `get-drive-encryption-keys.sh` [ładuje listę dostępnych kluczy](Szyfrowanie-dyskow#get-drive-encryption-keyssh) ze wszystkich znalezionych plików `bitlocker.keys` (jeśli występują na niej klucze przypisane do bieżącego dysku, są ładowane na samym początku listy)
- kolejne klucze są testowane w poszukiwaniu tego pasującego
- gdy zostanie znaleziony pasujący klucz, skrypt `save-drive-encryption-key.sh` zapisuje go w katalogu ["keys directory"](Szyfrowanie-dyskow#miejsce-przechowywania-kluczy)
