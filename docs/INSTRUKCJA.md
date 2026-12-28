# Instrukcja użytkownika GSC4 Manager

## Najpierw bezpieczeństwo

GSC4 Manager był testowany z firmware GSC-4 **1.12**. Przed pierwszą zmianą:

1. Połącz się z urządzeniem i odczytaj jego ustawienia.
2. Kliknij **Backup**.
3. Zachowaj wygenerowany plik `.gsc4backup` w bezpiecznym miejscu.
4. Sprawdź, czy wersja firmware wyświetlana przez aplikację odpowiada wersji urządzenia.

Wszystkie zmiany wykonujesz na własne ryzyko. Błąd połączenia lub przerwanie wieloetapowej operacji może pozostawić częściowo zaktualizowaną konfigurację.

## Połączenie

![Sekcja Connect](images/connect.png)

Aplikacja nie łączy się automatycznie.

- **Refresh ports** — odświeża listę portów COM systemu Windows.
- **Scan & select GSC-4** — sprawdza dostępne porty i wybiera urządzenie odpowiadające jako GSC-4.
- **Connect device** — otwiera wybrany port i sprawdza identyfikator urządzenia.
- **Read settings from device** — wykonuje pełny odczyt obsługiwanych ustawień globalnych, ekspresji, wyjść, urządzeń MIDI, banków i presetów.
- **Disconnect device** — zamyka port COM.

Okno instalacji sterownika ST VCP 1.5.0 pojawia się tylko wtedy, gdy system nie wykryje jego instalacji. Instalator żąda uprawnień administratora.

## Backup i przywracanie

### Backup

**Backup** odczytuje 1 115 obsługiwanych odpowiedzi urządzenia i zapisuje jeden plik `.gsc4backup`. Nie tworzy osobnych plików XML i nie zawiera firmware ani kompletnego obrazu pamięci flash.

### Restore

**Restore** sprawdza tożsamość urządzenia i wersję firmware, prosi o potwierdzenie i przywraca obsługiwane sekcje wraz z kontrolą odczytu.

Przywracanie nie jest atomowe. Po przerwaniu należy ponownie odczytać całe urządzenie i sprawdzić ostatnią zakończoną sekcję w komunikacie aplikacji.

Przywracane są obsługiwane ustawienia globalne, wejście MIDI, wyjścia, charakterystyka ekspresji, urządzenia MIDI, nazwy banków i pola presetów. Kalibracja ekspresji, ustawienia wah banku, aktywny bank/preset, dane tylko edytora i firmware nie są przywracane. Dla firmware starszego niż 1.13 pomijane jest też globalne przypisanie kontrolera ekspresji, ponieważ jego odczyt był niewiarygodny.

## Profile

- **Export profile** zapisuje edytowalną konfigurację do `.gsc4profile`.
- **Import profile** ładuje profil lokalnie; nie wysyła go automatycznie do kontrolera.
- Profil nie zastępuje kompletnego backupu urządzenia.

## Ustawienia

![Sekcja Settings](images/settings.png)

Sekcja Settings zawiera:

- Tylko banki użytkownika
- Podział pętli
- Tryb zmiany banku/presetu
- Ochronę kliknięcia
- Jednorazowe wysyłanie MIDI
- Układ klawiatury
- Zachowanie nazwy po zmianie presetu
- Przypisanie pętli do wah padów
- Widoczność modyfikatorów w edytorze
- Tryby sześciu wyjść
- Charakterystykę, okres i wartości ekspresji
- Kanał i funkcje wejścia MIDI

Obsługiwane zmiany są zapisywane po krótkiej przerwie i weryfikowane, jeśli firmware udostępnia wiarygodny odczyt.

## Urządzenia MIDI

![Sekcja MIDI devices](images/midi-devices.png)

Dostępnych jest dziesięć urządzeń MIDI. Każde ma:

- Nazwę i stan aktywny/nieaktywny
- Kanał MIDI 1–16
- Opcję wysyłania CC jako pierwszych
- Tryb tap-tempo, kontroler, wartość CC, numer i typ nuty
- Dwadzieścia nazwanych slotów kontrolerów z numerami CC

Zmiany są zapisywane w wybranym urządzeniu i sprawdzane przez ponowny odczyt.

## Banki i presety

![Sekcja Banks and presets](images/banks-presets.png)

Edytor pokazuje 100 banków i dziesięć presetów w każdym banku. Możliwe działania:

- Zmiana nazw banków
- Edycja nazw i trybu przełącznika nożnego
- Konfiguracja bufora, pętli i wyjść
- Dodawanie, zmiana i usuwanie działań MIDI
- Ustawienia ekspresji presetu
- Kopiowanie i wklejanie banków/presetów w bieżącej sesji
- Zapisywanie i używanie szablonów banków oraz presetów

Zmiany obsługiwane przez urządzenie są automatycznie zapisywane. Zmiany wykonane bez połączenia pozostają lokalne. Akcje Program Change przypisane do skonfigurowanego urządzenia MIDI są zapisywane i ponownie odczytywane razem z presetem. Ustawienia wah banku pozostają wyłącznie w edytorze, ponieważ ich format zapisu do urządzenia nie jest zweryfikowany.

## Działania MIDI

Przycisk **+/-** na kafelku MIDI otwiera edytor działań. Można dodać:

- Control Change przy użyciu skonfigurowanych funkcji kontrolera
- Program Change
- Wartości 0–127
- TOGGLE dla obsługiwanych działań CC
- Do 20 komunikatów na preset

## Szablony i historia sesji

- Kopie banków i presetów są dostępne do zamknięcia programu.
- Szablony banków używają plików `.gsc4bank`.
- Szablony presetów używają plików `.gsc4preset`.
- Zastosowanie szablonu wymaga potwierdzenia i zachowuje numer banku/presetu docelowego.

## Utilities

![Sekcja Utilities](images/utilities.png)

Sekcja Utilities zawiera:

- Lokalne nazwy pętli 1–6
- Lokalne nazwy przełączników 1–6
- Lokalizację logu aplikacji
- Najnowsze wpisy logu połączenia i protokołu

Nazwy pętli i przełączników są etykietami edytora i nie są wysyłane do kontrolera.

## Odzyskiwanie po błędzie

1. Przerwij dalszą edycję.
2. Sprawdź kabel USB, wybrany port COM i zasilanie urządzenia.
3. Połącz się ponownie i wykonaj **Read settings from device**.
4. Otwórz log w sekcji Utilities.
5. W razie potrzeby przywróć backup utworzony z tego samego urządzenia i tej samej wersji firmware.
