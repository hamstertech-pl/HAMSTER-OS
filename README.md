<p align="center">
  <img src="assets/logo.jpeg" alt="HAMSTER TECH" width="220">
</p>

# HAMSTER OS

Polski system operacyjny **HAMSTER OS** — neonowy wygląd HAMSTER TECH, własny pulpit i pasek zadań jak w Windowsie, wbudowany czat HAMSTER AI i sklep z aplikacjami. Oparty na Debianie 13, lekki i szybki — zużywa tylko ok. 0,5 GB RAM.

![Pulpit HAMSTER OS](assets/pulpit.png)

## Pobieranie

Najnowsza wersja: **HAMSTER OS v0.8.2 Neon** — pobierz ISO z wydania **[v0.8.2](https://github.com/hamstertech-pl/HAMSTER-OS/releases/tag/v0.8.2)** (wszystkie wersje: **[Releases](https://github.com/hamstertech-pl/HAMSTER-OS/releases)**).

- **VirtualBox:** utwórz maszynę z 1536 MB RAM, włącz EFI, podepnij pobrane ISO jako napęd optyczny i uruchom.
- **Pendrive:** nagraj ISO na pendrive (np. programem Rufus lub balenaEtcher) i uruchom komputer z pendrive'a.

Konto: `hamster` · hasło: `hamster`

> ⚠️ **Uwaga:** instalator systemu kasuje **cały wybrany dysk**. Przed instalacją zrób kopię ważnych plików i upewnij się, że wybrałeś właściwy dysk.

## Funkcje

### Pulpit i wygląd
- Neonowy pulpit z gamingową tapetą HAMSTER TECH (fioletowo-magenta i cyjanowy dym)
- Każde okno aplikacji ma cyjanową neonową obramówkę
- Identyczne, okrągłe przyciski okien (minimalizuj / maksymalizuj / zamknij) w każdej aplikacji
- Ikony na pulpicie można przeciągać, zaznaczać prostokątem i otwierać prawym przyciskiem (nowy folder, nowy plik, wklej, zmień tapetę)
- Działający Kosz na pulpicie — stan pusty/pełny, opróżnianie i przywracanie plików
- Widżety pulpitu: zegar z polską datą, obciążenie systemu (RAM/CPU), opcjonalnie pogoda i bateria
- Dźwięki systemu z przełącznikiem i głośnością w Ustawieniach
- Ekran startowy (boot logo) z logo HAMSTER TECH
- Dwuetapowy ekran blokady jak w Windowsie: tapeta z dużą godziną, potem pole hasła

### Pasek zadań i menu START
- Niski, szeroki pasek w kształcie spłaszczonego trapezu z cyjanową neonową ramką
- Przycisk START z logo, różowa wyszukiwarka „Szukaj w HAMSTER OS..."
- Ikony aplikacji jak w Windows 11: kreska pod otwartą aplikacją, klik minimalizuje/przywraca, aplikacje spoza przypiętych dokładają własną ikonę
- Przypinanie aplikacji do paska prawym przyciskiem
- Po prawej: powiadomienia, Wi-Fi, dźwięk, bateria z prawdziwym procentem i duża godzina — każde otwiera małe neonowe okienko jak w Windowsie
- Menu START ze ściętymi rogami, przypiętymi aplikacjami, szybkimi skrótami do folderów i szybkimi ustawieniami
- Wyszukiwarka na pasku i w menu START szuka aplikacji oraz plików i folderów

### HAMSTER AI (Beta)
- Czat AI po polsku, bez klucza i bez konta — wymaga tylko internetu
- Tryby: Normalny, Gaming, Kodowanie, Kreatywny
- Kilka darmowych dostawców AI w zapasie, czytelne komunikaty po polsku

![HAMSTER AI](assets/hamster-ai.png)

### HAMSTER Store
- Sklep z aplikacjami i grami, każda z własną neonową ikoną wektorową
- Prawdziwe instalowanie aplikacji z repozytorium Debiana, z paskiem postępu
- Kategorie, wyszukiwarka i zakładka „Co nowego"
- Zainstalowana aplikacja od razu pojawia się w menu START i w wyszukiwarce, bez restartu

![HAMSTER Store](assets/sklep.png)

### Pliki — jak w Windowsie
- Własny neonowy eksplorator plików po polsku
- Prawy przycisk na pliku/folderze: Otwórz, Wytnij, Kopiuj, Wklej, **Zmień nazwę**, Usuń, Usuń na stałe, Kompresuj do ZIP, Wypakuj ZIP, Otwórz w Terminalu, Kopiuj ścieżkę, Ustaw jako tapetę, Dodaj do ulubionych, Właściwości
- Nowy folder i nowy plik tekstowy, zaznaczanie wielu plików, przeciąganie między folderami
- Widok siatki i listy, sortowanie, miniatury zdjęć, pasek adresu z wpisywaniem ścieżki, wyszukiwarka w folderze
- Skróty jak w Windowsie: F2 (zmiana nazwy), Ctrl+C / Ctrl+X / Ctrl+V, Ctrl+Z (cofnij), Delete, Shift+Delete, Alt+Enter (Właściwości)
- Kosz z przywracaniem plików w oryginalne miejsce

![Menu prawego przycisku w Plikach](assets/pliki-menu.png)

### Aplikacje wbudowane
- **Przeglądarka** z neonową stroną startową HAMSTER OS (wyszukiwarka, zegar z polską datą, szybkie skróty)
- **Notatki** — lista, wyszukiwanie, automatyczne zapisywanie
- **Kalendarz** — siatka miesiąca, wydarzenia i przypomnienia z powiadomieniami
- **Kalkulator** — historia obliczeń, obsługa klawiatury
- **Menedżer zadań** — procesy, zużycie CPU/RAM, kończenie zadań
- **Zrzuty ekranu** — także klawiszem PrintScreen
- **Powiadomienia** — centrum powiadomień z licznikiem na pasku zadań
- **Terminal** w neonowym stylu HAMSTER OS
- Odtwarzacz multimediów do muzyki i filmów

### Ustawienia
- Układ jak w GNOME/Ubuntu, w neonowych kolorach
- Kolor akcentu (cyjan / magenta / fiolet), tapety, animacje, przezroczystość paska
- Procent baterii, format godziny, automatyczna blokada
- Sprawdzanie aktualizacji systemu

### Instalator
- Własny, lekki instalator po polsku
- Ostrzega przed wyczyszczeniem wybranego dysku i wymaga potwierdzenia
- Instalacja z UEFI i BIOS

## Wymagania

- Procesor 64-bitowy (amd64)
- 2 GB RAM (system zużywa ok. 0,5 GB, więc działa też na słabszym sprzęcie)
- Ok. 16 GB miejsca na dysku przy instalacji
- Internet do HAMSTER AI i instalowania aplikacji ze Sklepu

## O projekcie

HAMSTER OS to polski system tworzony w ramach HAMSTER TECH, oparty na Debianie 13 z lekką bazą Openbox i własną powłoką graficzną. Cały interfejs jest po polsku.
