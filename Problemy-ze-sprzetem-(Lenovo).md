Ta strona opisuje typowe problemy związane z uruchomieniem procesu eksfiltracji danych, dotyczące tylko sprzętu Lenovo (głównie laptopów).

Jeśli masz problem i nie możesz znaleźć tu jego opisu, zajrzyj też do [tego artykułu](Problemy-ze-sprzetem-(uniwersalne)) (opisuje on problemy uniwersalne, które występują **również** na sprzęcie Lenovo).

## Nie mogę dostać się do konfiguracji BIOS ani boot menu

Laptopy Lenovo dzielą się na 2 kategorie, w zależności od sposobu uruchamiania [menu rozruchowego](https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/lenovo-v-series-laptops/v14-iil/solutions/ht500216-recommended-way-to-enter-bios-ideapad):

1. Modele z przyciskiem "Novo" - wejście do menu rozruchowego możliwe jest po uruchomieniu ich za pomocą tego właśnie przycisku, zamiast przycisku zasilania:

   <img src="https://download.lenovo.com/km/media/images/HT500216/6_20160509100459.jpg">

   pokazuje się wówczas specjalne menu, pozwalające na przejście do konfiguracji BIOS, uruchomienie menu rozruchowego, uruchomienie testów sprzętu, bądź uruchomienie zainstalowanego systemu operacyjnego w normalnym trybie.

2. Modele bez przycisku "Novo" - niektóre z nich w ogóle nie mają żadnego menu rozruchowego. Postępowanie z takimi modelami:
   - podłączenie dysku USB (musi być wykryty podczas wchodzenia do konfiguracji BIOS)
   - wejście do konfiguracji BIOS po wciśnięciu F2 podczas startu laptopa
   - wyłączenie w konfiguracji opcji "Fast boot"
   - przestawienie kolejności dysków, dzięki czemu dysk z Funkcjonariuszem będzie uruchamiany przed wewnętrznym dyskiem twardym
   - zapisanie zmian i wyjście z konfiguracji

Przyciśnięcie F2 zbyt późno może doprowadzić do przypadkowego uruchomienia Windows - co może mieć 2 konsekwencje:

- Windows zobaczy i ["zapamięta"](https://kapitanhack.pl/2019/08/30/inf-sled/jak-sprawdzic-w-systemie-podpinane-urzadzenia-np-pendrive-usb/) w rejestrze systemowym Twój dysk z Funkcjonariuszem (model wewnętrzny, nazwę, numer seryjny urządzenia), przez co będzie można potem próbować udowodnić, że Twój konkretny dysk był w jakimś celu podłączany do tego konkretnego komputera
- ewentualne oprogramowanie zabezpieczające (wszelkiego rodzaju [systemy EDR/SIEM](https://github.com/funkcjonariusz/instrukcje/wiki/Systemy-DLP,-EDR,-SIEM-i-sposoby-ich-atakowania)) zauważy, policzy i zgłosi dalej informację o "nadprogramowych" restartach komputera, w tym tych wykonanych o potencjalnie nietypowych godzinach (np. w nocy czy w weekend)

Aby temu zapobiec, powinieneś uważnie obserwować [rozruch komputera](Proces-rozruchu-komputera) tak, aby być gotowym do natychmiastowego odłączenia dysku USB z Funkcjonariuszem, gdy tylko zobaczysz oznaki uruchamiania Windows.
