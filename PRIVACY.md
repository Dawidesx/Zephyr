# Polityka prywatności Zephyr

Ostatnia aktualizacja: 16 lipca 2026

Zephyr to darmowa, niekomercyjna aplikacja typu launcher/klient do gry Minecraft: Java Edition. Nie jest oficjalnym produktem Mojang ani Microsoftu i nie jest z nimi w żaden sposób powiązana ani zatwierdzona przez te firmy.

Ta polityka opisuje dokładnie, jakie dane Zephyr przetwarza, gdzie trafiają i dlaczego. Napisana jest tak, żeby odpowiadała temu, co aplikacja faktycznie robi - nie jest ogólnym szablonem.

## Najważniejsze w skrócie

- **Zephyr nie ma własnego serwera ani bazy danych.** To czysto lokalna aplikacja - wszystko, co zapisuje, zapisuje na Twoim dysku. Nie ma "konta Zephyr", nie ma rejestracji, nie ma naszego backendu, do którego Twoje dane trafiają.
- **Nie zbieramy żadnej telemetrii ani analityki.** Zephyr nie wysyła statystyk użycia, crash reportów ani żadnych innych danych do twórcy aplikacji. W kodzie źródłowym nie ma żadnego mechanizmu do tego służącego.
- Dane, które Zephyr przetwarza, płyną wyłącznie między Twoim komputerem a usługami stron trzecich, z których korzystasz świadomie (Microsoft, Mojang, Modrinth, serwery Minecraft, Discord) - nigdy przez serwery Zephyra, bo takich po prostu nie ma.

## Jakie dane są przetwarzane i gdzie trafiają

### Logowanie kontem Microsoft
Zephyr korzysta z oficjalnego mechanizmu logowania Microsoft (OAuth2) w celu uwierzytelnienia Cię w usługach Xbox Live i Minecraft Services. Proces logowania odbywa się bezpośrednio między Twoją przeglądarką/oknem logowania a serwerami Microsoftu - Zephyr (ani jego twórca) nigdy nie widzi Twojego hasła.

Po zalogowaniu Zephyr otrzymuje token dostępu oraz podstawowe dane profilu (nazwa gracza, UUID, adres URL Twojego aktualnego skina). Token jest zapisywany **wyłącznie lokalnie**, na Twoim dysku, w katalogu danych aplikacji. Jeśli Twój system operacyjny to obsługuje (Windows/macOS/większość dystrybucji Linuksa), token jest dodatkowo szyfrowany przez wbudowany w system mechanizm (Electron `safeStorage`, czyli DPAPI/Keychain/libsecret) - nie jest zapisywany jawnym tekstem.

### Zmiana skina
Gdy przesyłasz nowy skin albo resetujesz go do domyślnego, plik PNG i wybór modelu (slim/classic) są wysyłane bezpośrednio do oficjalnego API Mojang Services (`api.minecraftservices.com`) przy użyciu Twojego własnego tokenu. Zephyr nie przechowuje kopii przesłanych skinów.

### Lista serwerów
Adresy serwerów, które dodasz ręcznie lub do których połączysz się w grze, są zapisywane lokalnie. Sprawdzanie statusu serwera (MOTD, liczba graczy) polega na wysłaniu zapytania bezpośrednio do adresu tego serwera - czyli do administratora danego serwera, nie do Zephyra.

### Pobieranie gry i modów
Pliki gry (Minecraft, Fabric, Fabric API) są pobierane bezpośrednio z oficjalnych serwerów Mojang i Fabric. Mody z zakładki "Popularne mody" są pobierane bezpośrednio z Modrinth (api.modrinth.com) - to niezależny, publiczny serwis, z którego korzysta wiele launcherów. Zephyr nie pośredniczy w tych transferach ani ich nie loguje.

### Discord Rich Presence (opcjonalne)
Jeśli sam skonfigurujesz tę funkcję, Zephyr łączy się z lokalnie uruchomionym klientem Discord na Twoim komputerze (przez lokalne IPC, nie internet) i przekazuje mu status typu "Gra w [nazwa instancji]". Co Discord robi z tą informacją dalej, opisuje polityka prywatności Discorda - Zephyr nie ma wpływu na tę część i nie widzi Twoich danych z Discorda.

### Dane zapisywane lokalnie
Poniższe dane nigdy nie opuszczają Twojego komputera (poza wysyłką do usług opisanych wyżej, gdy z nich korzystasz):
- lista instancji, ich ustawienia (wersja, loader) i pliki gry (światy, zapisy, mody, konfiguracje)
- ustawienia aplikacji (RAM, ścieżka do Javy, motyw)
- stan włączenia/wyłączenia modułów HUD
- ulubione serwery

## Z kim dzielimy się danymi

Z nikim - poza usługami, z których świadomie korzystasz w trakcie używania aplikacji (Microsoft/Xbox Live/Mojang, Modrinth, serwer Minecrafta, do którego się łączysz, oraz opcjonalnie Discord). Zephyr nie sprzedaje, nie udostępnia ani nie monetyzuje żadnych danych, ponieważ ich po prostu nie zbiera na żadnym własnym serwerze.

## Twoje dane, Twoja kontrola

Ponieważ wszystko jest zapisane lokalnie, masz nad tym pełną kontrolę:
- Wylogowanie w aplikacji usuwa zapisany token logowania.
- Usunięcie instancji usuwa jej pliki (światy, mody, konfiguracje) z dysku.
- Odinstalowanie aplikacji i usunięcie jej katalogu danych (standardowa lokalizacja danych aplikacji Electron dla Twojego systemu) usuwa wszystko, co Zephyr kiedykolwiek zapisał.

## Dzieci i wiek

Zephyr nie weryfikuje wieku użytkownika - obowiązują tu zasady konta Microsoft/Minecraft, którym się logujesz. Jeśli logujesz się kontem należącym do dziecka, odpowiedzialność za nadzór nad korzystaniem z aplikacji spoczywa na opiekunie, zgodnie z warunkami Microsoft/Mojang dla takich kont.

## Zmiany w tej polityce

Jeśli funkcjonalność aplikacji się zmieni w sposób wpływający na przetwarzanie danych, ten dokument zostanie odpowiednio zaktualizowany wraz z nową wersją aplikacji.

## Kontakt

To projekt hobbystyczny/niezależny, bez formalnej struktury firmy. Pytania dotyczące prywatności możesz zgłaszać przez repozytorium projektu.
