### Po starcie systemu widzę na konsoli dziwne błędy:

`/opt/drivebadger/internal/kali/get-persistent-partitions.sh: 7: echo: echo: I/O error`

`dislocker: error while loading shared libraries: libfuse.so.2: cannot open shared object file: No such file or directory`

Takie lub bardzo podobne komunikaty błędów pojawiają się, jeśli podłączyłeś do komputera więcej niż jeden dysk z Funkcjonariuszem (przypadkowo, albo np. próbujesz używać osobnych dysków do [rozruchu](Proces-rozruchu-komputera) i do zbierania danych - to nie zadziała).

**Rozwiązanie:**

- Upewnij się, że do komputera podłączony jest tylko jeden dysk USB z Funkcjonariuszem. Następnie zrestartuj komputer.
