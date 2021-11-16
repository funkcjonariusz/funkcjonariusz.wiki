# TODO: translate

[Kali Linux](https://en.wikipedia.org/wiki/Kali_Linux) to dystrybucja systemu Linux skupiająca się na bezpieczeństwie IT, oparta na dystrybucji [Debian](https://en.wikipedia.org/wiki/Debian). Została wybrana jako system bazowy dla narzędzia Funkcjonarius, ponieważ dostarcza:

- bardzo wygodny [system rozruchu](https://github.com/drivebadger/drivebadger/wiki/Understanding-the-boot-process) z Debiana
- cały podsystem `systemd`/`udevd` z Debiana (w tym reguły udevd) - dzięki temu system po starcie poprawnie rozpoznaje i automatycznie konfiguruje różne urządzenia
- regularne aktualizacje całego oprogramowania systemowego (w tym powyższych komponentów)
- dodatkowo mechanizm obsługi stałych partycji zewnętrznych na dane w trybie Live (z ang. "persistent partitions") - tj. system w trybie Live, po ręcznym wybraniu tej opcji, automatycznie montuje dodatkową, trzecią partycję, jako tzw. overlay, na której zapisywane są nowe pliki, a także zmiany w plikach systemowych - zmiany te są widoczne pomiędzy restartami systemu, możliwe jest też [szyfrowanie LUKS](https://github.com/drivebadger/drivebadger/wiki/LUKS-performance) takiej partycji, dzięki czemu eksfiltrowane dane są bezpieczne na wypadek przechwycenia Twojego nośnika przez osoby trzecie

# Supported hardware architectures

Kali Linux currently supports several architectures, and [provides ready to use Live ISO images](https://www.kali.org/downloads/) for 3 main architectures:

- 32-bit and 64-bit - standard Intel architectures
- ARM64 - for [Mac M1](https://support.apple.com/en-us/HT211814) computers (2020+ models)
