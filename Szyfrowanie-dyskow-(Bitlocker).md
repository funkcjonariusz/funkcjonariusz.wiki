Funkcjonariusz jest w stanie automatycznie wykryć i odszyfrować w locie partycje zaszyfrowane Bitlockerem, pod warunkiem że dysponujesz **kluczem odzyskiwania**, albo na dysku jest akurat zapisany [klucz jawny](https://sekurak.pl/jak-dostac-sie-do-danych-zabezpieczonych-bitlockerem-zrob-sobie-aktualizacje-systemowa/) (pozostawiony przez Windows Update).

Nie są obsługiwane pozostałe typy kluczy: PIN, hasło użytkownika, pliki FVEK/VMK, oraz interakcja z modułem TPM (nie da się ich w całości zautomatyzować).

## Jak skonfigurować klucze odzyskiwania?

Zobacz repozytorium [keys-bitlocker-demo](https://github.com/drivebadger/keys-bitlocker-demo). Zawiera ono przykładowy plik `bitlocker.keys`.

Możesz stworzyć wiele takich repozytoriów - np. dzieląc wszystkie posiadane klucze wg działów atakowanej firmy (albo wg dowolnego innego kryterium). Każde takie repozytorium powinno:

- być sklonowane na Twój dysk jako katalog `/opt/drivebadger/config/keys-bitlocker-twojanazwa`
- zawierać plik `bitlocker.keys` z odpowiednią zawartością (patrz niżej)

Lokalny katalog `/opt/drivebadger/config/keys-bitlocker-twojanazwa` tak naprawdę nie musi zawierać podkatalogu `.git`, ani być kopią repozytorium - równie dobrze może to być ręcznie wgrany katalog, który będziesz aktualizował w inny sposób. Natomiast jeśli będzie to kopia repozytorium, będziesz mógł wszystkie takie katalogi aktualizować jednym skryptem: `/opt/drivebadger/update.sh`.

## Format pliku `bitlocker.keys`

`bitlocker.keys` file can contain:

- Bitlocker recovery keys, one per line
- comments starting from `#` sign (without leading spaces)
- empty lines

Example `bitlocker.keys` file:

```
# my laptop 1
123456-123456-123456-123456-123456-123456-123456-123456

# my laptop 2
987654-321987-987654-321987-987654-321987-987654-321987
```

## How the keys are matched to encrypted partitions

As opposed to other encryption schemes, Bitlocker encrypted partitions are not detected by `systemd`/`udevd` and not accessible via UUID. Therefore, they are detected in a special way, after processing all partitions that have assigned UUID:

- each UUID-less partition is checked against the concatenated list of recovery passwords from all `bitlocker.keys` files
- when a matching key is found, it's saved into `bitlocker.key` file in the same path, where exfiltrated files are stolen - so it can be easily reused