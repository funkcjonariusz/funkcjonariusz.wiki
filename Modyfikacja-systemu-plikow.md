Główną funkcjonalnością Funkcjonariusza jest eksfiltracja danych. Natomiast posiada on też funkcjonalność **modyfikacji eksfiltrowanych systemów plików** - tj. tworzenia plików i katalogów, zapisu danych, zmian nazw, kasowania itp.

Funkcjonalność ta w oryginalnym projekcie [Drive Badger](https://github.com/funkcjonariusz/projekt/wiki/Pytania#funkcjonariusz-vs-drive-badger) (wersji Funkcjonariusza kierowanej na rynek międzynarodowy) nazywa się "filesystem injection", a rozszerzenia ją realizujące "injectorami". W repozytorium [injectors-playground](https://github.com/drivebadger/injectors-playground) znajdziesz przykładowe injectory, na podstawie których możesz tworzyć własne rozwiązania.


## Injectory

Injectory to proste skrypty, instalowane (bardzo podobnie do [hooków](Hooki)) w katalogu `/opt/drivebadger/injectors`. Są one uruchamiane:

- po zakończeniu eksfiltracji danych z partycji lub udziału sieciowego, oraz
- po przemontowaniu jej w trybie do zapisu (jeśli urządzenie i system plików pozwalają na zapis)

Injector jest katalogiem (lokalnym lub kopią roboczą repozytorium) zawierającym skrypt o nazwie `injector.sh` i opcjonalnie inne pliki (np. zdjęcia, które mają być kopiowane na modyfikowane systemy plików). Skrypt ten otrzymuje w parametrze `$1` ścieżkę do zamontowanego systemu plików i może w ramach tego systemu robić właściwie cokolwiek. Należy jednak pamiętać o kilku ograniczeniach:

- **nie ma opcji "cofnij"**
- uprawnienia plików i katalogów nie działają
- system plików jest zamontowany w trybie case-sensitive, również NTFS (więc np. `C:\Windows` to co innego niż `C:\WINDOWS`)
- zaawansowane funkcjonalności systemu plików, specyficzne dla systemu operacyjnego (np. [NTFS Alternate Data Streams](https://blog.malwarebytes.com/101/2015/07/introduction-to-alternate-data-streams/)) są wyłączone i niedostępne nawet do odczytu

## Czy zapis zawsze jest możliwy?

Nie. Injectory działają na zasadzie "best effore" - czyli zapis może się udać, ale jeśli się nie uda, to nie będzie to błędem.

Injectory mogą się nie uruchomić, albo mogą nie być w stanie zmodyfikować systemu plików - np.:

1. Sterownik FUSE do danego systemu plików nie obsługuje zapisu (np. sterownik do systemów plików Apple obsługuje wyłącznie odczyt).
2. Nośnik pod spodem nie obsługuje zapisu, np.:
   - płyta CD/DVD
   - pen drive z fizyczną blokadą zapisu
   - udział NFS wyeksportowany w trybie tylko do odczytu
3. Operacja `mount` w trybie `rw` zwraca błąd z dowolnej innej przyczyny - np. system plików NTFS, który nie został czysto zamknięty, może być zamontowany pod Linuxem tylko do odczytu.
4. Na eksfiltrowanym dysku było zbyt wiele danych i proces eksfiltracji został przerwany przez użytkownika, albo skończyło się miejsce na docelowym dysku. W takim wypadku injector w ogóle nie zostanie uruchomiony.

## Data exfiltration and injection general flow

Drive Badger processes all partitions in particular order:

1. Mounts partition as read-only.
2. Processes hooks.
3. Performs actual data exfiltration (rsync).
4. Unmounts partition.
5. If any injector script is found:
   - mounts partition once again as read-write
   - runs chosen injector script
   - unmounts it again

Exception: [VeraCrypt](Encryption-support-(VeraCrypt)) system partitions are opened in read-write mode from the beginning, and then exfiltrated and injected in a single run.

## Order of choosing injector to run

Injectors are selected by `get-injector-script.sh` script. It implements the following logic:

1. Check for injector specific to partition UUID. If **not** exist, then...
2. Check for injector specific to filesystem/encryption/share type and drive serial number. If not exist, then...
3. Check for injector specific to filesystem/encryption/share type.

And only the first (best matched) injector is executed.

This means that:

1. UUID-based injectors are the best choice, since they're executed against only one specific partition.

2. Injectors specific to drive serial number are executed against all partitions on given drive. For example, typical Linux box contains at least 2 `ext4` partitions: `/` and `/boot`, and optionally more: `/home`, `/var`, `/tmp` and so on. So, such injectors need to implement checking for additional conditions, before attempting to make any changes.

3. Injectors specific only to filesystem/encryption/share type **should be used only in special circumstances and with caution, since they can easily cause irreparable damage**. In general, such injectors are meant to run in environment, that is seen for the first time (without any previous exfiltration or other research).

## Injectors and drive encryption

Injectors works with encrypted drives with some limitations:

1. Bitlocker and VeraCrypt partitions can't be matched by UUID.
2. `bitlocker`, `veracrypt` and `luks` encryption types overwrite filesystem types:
   - `ext4` partitions encrypted by LUKS can only be matched by `luks` type, not `ext4`
   - similar for NTFS: `bitlocker`, `veracrypt` instead of `ntfs`

## Examples

[`injectors-playground`](https://github.com/drivebadger/injectors-playground) repository contains several examples of simple injectors, that check for existence of particular directory to make sure, that they process correct partition, and then create a simple text file.

Amongst them, there are a bit more interesting examples:
- scripts that [injects ssh public key](https://github.com/drivebadger/injectors-playground/tree/master/luks) into `/root/.ssh/authorized_keys` file on all LUKS encrypted partitions
