Funkcjonariusz jest w stanie automatycznie wykryć i odszyfrować w locie partycje zaszyfrowane Bitlockerem, pod warunkiem że dysponujesz **kluczem odzyskiwania**, albo na dysku jest akurat zapisany [klucz jawny](https://sekurak.pl/jak-dostac-sie-do-danych-zabezpieczonych-bitlockerem-zrob-sobie-aktualizacje-systemowa/) (pozostawiony przez Windows Update).

Nie są obsługiwane pozostałe typy kluczy: PIN, hasło użytkownika, pliki FVEK, oraz interakcja z modułem TPM (nie da się ich w całości zautomatyzować).

## How to provide decryption keys?

See [keys-bitlocker-demo](https://github.com/drivebadger/keys-bitlocker-demo) repository. It contains a sample `bitlocker.keys` file.

You can configure multiple such repositories - each such repository should:

- be cloned to `/opt/drivebadger/config/keys-bitlocker-yourchosenname` local directory on your Drive Badger persistent partition
- contain `bitlocker.keys` file with proper contents (see below)

Local directory doesn't need to contain `.git` subdirectory, in fact it can be just "floating" directory (created by hand or script, without repository). However if it does, then you can update it automatically using `/opt/drivebadger/update.sh` (in just 1 step for all repositories).

## `bitlocker.keys` file format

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