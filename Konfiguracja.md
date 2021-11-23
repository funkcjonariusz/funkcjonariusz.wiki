Funkcjonariusz jest konfigurowany za pomocą specjalnych repozytoriów konfiguracyjnych, wgrywanych do katalogu `/opt/drivebadger/config`. Każde takie repozytorium powinno zawierać 1 lub więcej plików konfiguracyjnych, o nazwach i zawartości opisanych niżej.


# Pliki konfiguracyjne

Poszczególne typy plików konfiguracyjnych są rozpoznawane po nazwach:

- `exclude.list` - reguły wykluczeń rsync, ograniczające ilość plików do eksfiltracji (niżej lista przykładowych repozytoriów)
- `bitlocker.keys` - [klucze odzyskiwania Bitlocker](Szyfrowanie-dyskow-(Bitlocker))
- `filevault.keys` - [hasła i klucze odzyskiwania Apple FileVault](Szyfrowanie-dyskow-(FileVault))
- `veracrypt.keys` - [hasła VeraCrypt](Szyfrowanie-dyskow-(VeraCrypt))
- `luks.keys` - [hasła LUKS](Szyfrowanie-dyskow-(LUKS))
- `ignore.uuid` - partycje ignorowane przez [Funkcjonariusza Mobilnego](https://github.com/funkcjonariusz/mobilny/wiki) (np. z obrazem samego [Kali Linuxa](Kali-Linux))
- `target.uuid` - partycje [docelowe na dane](https://github.com/drivebadger/mobilebadger/wiki/Data-storage) dla Funkcjonariusza Mobilnego

Każdy z powyższych plików może występować w więcej niż jednym repozytorium - **zawartość wielu plików jest wówczas łączona**. Większość plików (z wyjątkiem `exclude.list`) obsługuje komentarze i puste linie - są one wycinane podczas ładowania konfiguracji.


# Repozytoria konfiguracyjne

Repozytoria konfiguracyjne powinny być klonowane do katalogu `/opt/drivebadger/config` jako podkatalogi - np. `/opt/drivebadger/config/exclude-windows` czy `/opt/drivebadger/config/keys-luks-twojanazwa`.

Każdy taki lokalny katalog `/opt/drivebadger/config/twojanazwa` tak naprawdę może być:
- kopią roboczą repozytorium Git
- kopią roboczą repozytorium Subversion
- zwykłym katalogiem (wgranym i zarządzanym ręcznie, albo generowanym przez jakieś narzędzia zewnętrzne)

**Katalogi będące prawidłowymi kopiami roboczymi można zaktualizować za jednym podejściem**, skryptem `/opt/drivebadger/update.sh` (obsługuje on również repozytoria prywatne pod warunkiem, że prawidłowo skonfigurujesz klucze ssh pozwalające na dostęp do nich) - w przypadku zwykłych katalogów musisz samodzielnie zadbać o ich aktualność.

**Jeśli nie jesteś pewien, czy jakiś element konfiguracji może być jawny, lepiej po prostu umieść go w repozytorium prywatnym**.


## Gotowe repozytoria

Poniższe repozytoria są rozwijane jako element projektu, możesz więc polegać na ich aktualności i jakości. Możesz również wykonać forka każdego z tych repozytoriów i rozwijać go samodzielnie w pożądanym kierunku.

- [`exclude-windows`](https://github.com/drivebadger/exclude-windows) - reguły wykluczające pliki systemowe Windows, sterowniki, oprogramowanie OEM, czytniki PDF i biurowe aplikacje open source często instalowane standardowo (Firefox, Thunderbird, LibreOffice)
- [`exclude-linux`](https://github.com/drivebadger/exclude-linux) - reguły wykluczające katalogi systemowe w systemach Linux
- [`exclude-macos`](https://github.com/drivebadger/exclude-macos) - reguły wykluczające katalogi systemowe w systemach Mac OS
- [`exclude-antivirus`](https://github.com/drivebadger/exclude-antivirus) - reguły wykluczające bazy sygnatur wirusów i inne elementy programów antywirusowych
- [`exclude-software`](https://github.com/drivebadger/exclude-software) - reguły wykluczające katalogi związane z popularnym oprogramowaniem, ale instalowanym już raczej indywidualnie
- [`exclude-devel`](https://github.com/drivebadger/exclude-devel) - reguły wykluczające różnego rodzaju pliki robocze, indeksy itp. związane z programowaniem
- [`exclude-user`](https://github.com/drivebadger/exclude-user) - reguły wykluczające pliki multimedialne (z wyjątkiem zdjęć), gry i ich launchery, dane telemetryczne, pliki cache i inne związane z bieżącą aktywnością użytkownika
- [`exclude-erp`](https://github.com/drivebadger/exclude-erp) - reguły wykluczające pliki związane z systemami ERP
- [`ignore-known`](https://github.com/drivebadger/ignore-known) - lista dobrze znanych UUID-ów dla [Funkcjonariusza Mobilnego](https://github.com/drivebadger/mobilebadger/wiki/Data-storage)


## Repozytoria demonstracyjne

Poniższe repozytoria **nie są przeznaczone do bezpośredniego użytku**, ale jako przykłady. Docelowe repozytoria powinieneś stworzyć od zera - ze względów bezpieczeństwa powinny to być repozytoria prywatne.

- [`target-demo`](https://github.com/drivebadger/target-demo) - przykładowa konfiguracja dysków używanych do ataku dla [Funkcjonariusza Mobilnego](https://github.com/drivebadger/mobilebadger/wiki/Data-storage)
- [`keys-bitlocker-demo`](https://github.com/drivebadger/keys-bitlocker-demo) - przykładowy plik `bitlocker.keys`
- [`keys-filevault-demo`](https://github.com/drivebadger/keys-filevault-demo) - przykładowy plik `filevault.keys`
- [`keys-veracrypt-demo`](https://github.com/drivebadger/keys-veracrypt-demo) - przykładowy plik `veracrypt.keys`
- [`keys-luks-demo`](https://github.com/drivebadger/keys-luks-demo) - przykładowy plik `luks.keys`


## Repozytorium publiczne czy prywatne?

Funkcjonariusz i Funkcjonariusz Mobilny obsługują repozytoria prywatne Git. Skrypt `/opt/drivebadger/update.sh` pozwala aktualizować repozytoria zarówno publiczne jak i prywatne za jednym podejściem, pod warunkiem, że prawidłowo skonfigurujesz klucze ssh pozwalające na dostęp do tych drugich. Dlatego też, **jeśli nie jesteś pewien, czy jakiś element konfiguracji może być jawny, lepiej po prostu umieść go w repozytorium prywatnym**.



## Installing

1. Choose, which repositories do you want to use. Each repository can be either cloned directly (as below), or you can fork it, make your changes, and clone your forked version.

2. Clone chosen repositories, by running the following command from your Kali Linux terminal (see [step 2](Installing#second-stage---installing-drive-badger)):

`git clone https://github.com/drivebadger/chosen-repository /opt/drivebadger/config/chosen-repository`



## Deploying a private repository

1. Create a private repository (the below example assumes `yourgithublogin` as your Github login, and `target-yourchosenname` as your private repository name).

2. Create a [deploy key](https://docs.github.com/en/developers/overview/managing-deploy-keys), on each device separately:

```
/opt/drivebadger/internal/git/key.sh targets
```

Generated key will be displayed on console, and it will end with the hostname of local device (setting proper hostnames helps in later management of lost/broken/retired devices).

3. Go to this address and add generated deploy key to your private repository:

https://github.com/yourgithublogin/target-yourchosenname/settings/keys

4. Deploy the repository to the device:

```
GIT_SSH=/opt/drivebadger/internal/git/helper.sh \
	GIT_KEY=~/.ssh/id_github_targets \
	git clone \
	git@github.com:yourgithublogin/target-yourchosenname.git \
	/opt/drivebadger/config/target-yourchosenname
```

Once you've done it properly, `/opt/drivebadger/update.sh` script will automatically discover all deploy keys and will pull updates also from private repositories.





# Writing your own configuration files

## Writing your own `exclude.list` files

1. Empty lines are allowed.
2. Comments are NOT allowed.
3. Duplicated rules are allowed.
4. All rules are case sensitive.

## Writing your own `*.keys` files

1. Empty lines are allowed.
2. Comments are allowed.
3. Comments must start from `#` as the first character in line (no leading spaces allowed).
4. All keys/passwords can be split into multiple `*.keys` files.
5. Duplicated keys/passwords are allowed, both in the same file and across the files.

## Writing your own `*.uuid` files

1. Empty lines are allowed.
2. Comments are allowed.
3. Comments must start from `#` as the first character in line (no leading spaces allowed).
4. All UUIDs can be split into multiple `*.uuid` files.
5. Duplicated UUIDs are allowed, both in the same file and across the files.
6. After each update, `/opt/drivebadger/internal/mobile/rebuild-uuid-lists.sh` script needs to be run.
