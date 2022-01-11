Głównym źródłem przewagi Funkcjonariusza nad rozwiązaniami ad-hoc jest ponad 400 unikalnych reguł wykluczających, które redukują ilość danych do skopiowania średnio o ok. 95%, poprzez pominięcie katalogów i plików o niskiej wartości (np. wewnętrznych podkatalogów systemowych Windows) - dzięki temu cała operacja trwa wielokrotnie krócej (na typowym komputerze biurowym poniżej 2 minut).

Zobacz też pozostałe [przewagi Funkcjonariusza](https://github.com/funkcjonariusz/projekt/wiki/Pytania#po-co-mi-funkcjonariusz-skoro-mog%C4%99-zrobi%C4%87-to-r%C4%99cznie-albo-prostym-skryptem).

## Podział funkcjonalny

Reguły podzielone są na kilka grup funkcjonalnych. Każdą z tych grup może być [wgrywana](Konfiguracja) na urządzenia z Funkcjonariuszem lub [Funkcjonariuszem Mobilnym](Funkcjonariusz-Mobilny) niezależnie od pozostałych:

- [`exclude-windows`](https://github.com/drivebadger/exclude-windows) - reguły wykluczające pliki systemowe Windows, sterowniki, oprogramowanie OEM, czytniki PDF i biurowe aplikacje open source często instalowane standardowo (Firefox, Thunderbird, LibreOffice)
- [`exclude-linux`](https://github.com/drivebadger/exclude-linux) - reguły wykluczające katalogi systemowe w systemach Linux
- [`exclude-macos`](https://github.com/drivebadger/exclude-macos) - reguły wykluczające katalogi systemowe w systemach Mac OS
- [`exclude-antivirus`](https://github.com/drivebadger/exclude-antivirus) - reguły wykluczające bazy sygnatur wirusów i inne elementy programów antywirusowych
- [`exclude-software`](https://github.com/drivebadger/exclude-software) - reguły wykluczające katalogi związane z popularnym oprogramowaniem, ale instalowanym już raczej indywidualnie
- [`exclude-devel`](https://github.com/drivebadger/exclude-devel) - reguły wykluczające różnego rodzaju pliki robocze, indeksy itp. związane z programowaniem
- [`exclude-user`](https://github.com/drivebadger/exclude-user) - reguły wykluczające pliki multimedialne (z wyjątkiem zdjęć), gry i ich launchery, dane telemetryczne, pliki cache i inne związane z bieżącą aktywnością użytkownika

## Szczegóły techniczne

Właściwy proces eksfiltracji realizowany jest narzędziem [`rsync`](https://github.com/drivebadger/drivebadger/blob/master/internal/generic/rsync-partition.sh), z parametrami `--exclude-from` dla każdego pliku z zestawem reguł.

Każda grupa funkcjonalna reguł utrzymywana jest w postaci osobnego repozytorium Git, w którym znajduje się plik o nazwie `exclude.list`. Repozytoria te są rozwijane jako element projektu, możesz więc polegać na ich aktualności i jakości. Możesz również wykonać forka każdego z tych repozytoriów i rozwijać go samodzielnie w pożądanym kierunku - w tym [tworząc](Konfiguracja#tworzenie-w%C5%82asnych-plik%C3%B3w-konfiguracyjnych) całkiem nowe zestawy.
