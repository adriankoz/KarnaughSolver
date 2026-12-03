# Karnaugh Solver

Interaktywny minimalizator funkcji boolowskich w jednym pliku HTML — mapa Karnaugh, parser wzorów, tablica prawdy (pełna i uproszczona), archiwum zapisanych funkcji oraz eksport do XLSX/TXT.

Demo: https://claude.ai/artifact/YQZaMYoeHGVvvpXd1vfVUg

## Funkcje

- **Mapa Karnaugh dla 2–4 zmiennych** — klik na komórkę cyklicznie przełącza wartość `0 → 1 → X → 0` (X = don't care).
- **Parser wzorów logicznych** — zamiast klikać komórki, możesz wpisać gotowy wzór i od razu wypełnić mapę.
- **Minimalizacja metodą Quine–McCluskeya** — wyznacza wszystkie implikanty pierwsze i minimalne pokrycie (z obsługą don't care), wynik jako czytelna postać SOP.
- **Wizualizacja grup** — wokół komórek należących do tego samego implikantu rysowana jest spójna pętla (z uwzględnieniem zawijania mapy na krawędziach), każda grupa w innym kolorze, z legendą.
- **Tablica prawdy pełna i uproszczona** — druga wersja automatycznie pomija zmienne, które nie mają wpływu na wynik (nie występują w zminimalizowanym wzorze).
- **Archiwum** — zapisywanie, wczytywanie do edycji i usuwanie rozwiązanych funkcji, razem z pełnym (nieuproszczonym) wzorem, jeśli taki wpisałeś — „Wczytaj” przywraca go z powrotem do pola „Wpisz funkcję”. Wewnątrz Claude (Artifacts) trwałe, przeżywa odświeżenie strony; otwarte jako zwykły plik HTML — trzyma się w pamięci karty przeglądarki (więc warto eksportować).
- **Eksport / import**
  - eksport do **JSON** — plik przechowuje tylko surowe funkcje (nazwa, zmienne, komórki); wzór i tablice są dogenerowywane przy wczytaniu, więc nic się nie dubluje,
  - **wczytywanie archiwum z pliku JSON** (ten sam plik, który wyeksportowałeś — także na innym urządzeniu albo w innej przeglądarce),
  - eksport do **XLSX** — przyciski „Pełne” i „Uproszczone” w osobnej, wyraźnie wydzielonej sekcji; po jednym arkuszu na funkcję, wymaga wczytania biblioteki SheetJS (patrz niżej).
- Jasny/ciemny motyw, obsługa klawiatury, responsywny układ.

## Notacja wzoru

| Operator | Zapis |
|---|---|
| Negacja (NOT) | `x'`, `~x`/`x~` (przed lub po zmiennej) lub `!x` (apostrof/tylda też po nawiasie, np. `(x+y)'`) |
| Koniunkcja (AND) | zmienne obok siebie, np. `xy`, albo jawnie `x*y` |
| Alternatywa (OR) | `+` |
| Grupowanie | nawiasy, np. `(x'+z)'+x*y'+z*x` |

## Użycie

1. Otwórz `karnaugh_solver.html` w przeglądarce.
2. Ustaw liczbę zmiennych i (opcjonalnie) ich nazwy.
3. Wypełnij mapę klikając komórki albo wpisz wzór i kliknij „Wstaw do mapy”.
4. Odczytaj zminimalizowaną postać, podświetlone grupy i tablicę prawdy (pełną i uproszczoną).
5. Zapisz funkcję w archiwum, eksportuj do JSON/XLSX albo wczytaj wcześniejszy plik JSON (np. `archiwum_lab04_przyklad.json` — gotowe 6 zadań z laboratorium nr 4).

## Uwaga dot. uruchamiania

To pojedynczy, samodzielny plik HTML (vanilla JS, bez budowania) — działa od razu po otwarciu, także lokalnie (dwuklik) albo z GitHub Pages, bez żadnego backendu.

- **Wewnątrz Claude (claude.ai Artifacts)** archiwum jest dodatkowo trwale zapisywane (capability `db`), a eksport plików korzysta z natywnego dialogu zapisu (`downloads`).
- **Poza Claude** (lokalnie, na GitHub Pages, w dowolnej przeglądarce) wszystko nadal działa: mapa, parser, tablice, archiwum (tylko w pamięci bieżącej karty — zniknie po odświeżeniu, więc eksportuj do JSON) i eksport/import plików przez zwykłe mechanizmy przeglądarki.
- Eksport do XLSX wymaga wczytania biblioteki SheetJS z CDN — jeśli otwierasz plik bez dostępu do internetu (czyste `file://`, bez serwera), ten jeden przycisk pokaże komunikat i nie zadziała; JSON i reszta solvera działają zawsze offline.

## Stack

- Vanilla JavaScript (bez frameworków, bez budowania)
- [SheetJS (xlsx)](https://sheetjs.com/) — generowanie plików `.xlsx`
- Google Fonts: Space Grotesk, Inter, JetBrains Mono
