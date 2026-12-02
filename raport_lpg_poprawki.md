# Raport: poprawki strony /lpg-universal/

Data: 2026-12-02. Punkt wyjścia: main = d5321e9.

## Stan repozytorium
- `git status`: czysto (poza nieśledzonymi `polecenie_lpg_poprawki.md`, `raport_strona.md`), „up to date with origin/main”.
- `git fetch` **nie zadziałał**: remote `origin` wskazuje na `/home/piokop/Projekty/ioConnect6/kod/io-connect-site-repo`, którego nie ma.
  Zgodności z originem nie dało się więc sprawdzić na żywo; przyjąłem Twoje potwierdzenie, że main = d5321e9 jest aktualny.
- Push nie był wykonywany.

## Commity (lokalne)
1. `LPG: nazwy sterowników zgodne z aplikacją 0.8.11, podpisy zrzutów, mniej powtórzeń` – tylko `lpg-universal/index.html`.
2. `LPG: nagłówek bez wychodzenia poza ekran` – `lpg-universal/index.html` + `style.css` + ten raport.

## 1. Poziome przewijanie
**Przyczyna:** `.hero` miał kolumny `minmax(480px, 1fr) 708px` + odstęp 26 px = minimum 1214 px,
a sama sekcja ma szerokość `min(100vw − 40px, 1280px)`. Przy szerokości okna od 861 do ~1254 px
siatka była szersza niż sekcja i zdjęcie wychodziło za prawą krawędź (przy 1024 px: zawartość na 1234 px).
Przy 360/768 nie występowało (działa układ mobilny), przy 1280/1920 też nie – ale np. laptop 1024 lub
1280 px z oknem nie na cały ekran miał poziomy pasek.

**Poprawka** (bez `overflow-x: hidden`):
- `lpg-universal/index.html`: sekcja nagłówka dostała dodatkową klasę `hero-lpg`; wersja arkusza `style.css?v=18-lpg` → `v=19-lpg` (żeby przeglądarki nie trzymały starego CSS).
- `style.css`: dopisany na końcu blok tylko dla `.hero.hero-lpg` – kolumny elastyczne `minmax(0, 1fr) minmax(0, 1.4fr)`
  (przy pełnej szerokości proporcje praktycznie jak dotąd: ~506 / 708 px), `min-width: 0` dla tekstu i jedna kolumna poniżej 860 px.
  Reguł wspólnych (`.hero` itd.) nie zmieniałem, więc ioConnect6 i strona główna wyglądają jak przedtem.

**Weryfikacja** (Chromium headless/Playwright, `scrollWidth` dokumentu vs szerokość okna, cała strona, wszystkie sekcje):

| Szerokość | Wynik |
|---|---|
| 360 px | OK – brak poziomego przewijania |
| 768 px | OK |
| 861 px | OK (wcześniej przewijanie) |
| 1024 px | OK (wcześniej przewijanie, 1234 px) |
| 1180 px | OK (wcześniej przewijanie) |
| 1254 px | OK |
| 1280 px | OK |
| 1920 px | OK |

Uwagi: na telefonie (≤560 px) zrzuty aplikacji są w poziomej karuzeli – przewija się ona wewnątrz siebie,
strona nie. W headless pasek przewijania ma szerokość 0; przy klasycznym pasku (np. Windows, ~15–17 px)
prawa krawędź nagłówka wypada w `100vw − pasek/2 − 20 px`, czyli nadal w oknie.

**Do Twojej decyzji (nie ruszałem):** strona **ioConnect6** ma ten sam błąd – poziome przewijanie przy 861, 1024 i 1180 px
(wspólna reguła `.hero`). Poprawka byłaby analogiczna (te same kolumny elastyczne).

## 2. Tabela „Rodziny i profile transmisji”
- Nagłówek kolumny: „Sterowniki”.
- Starsze sterowniki STAG – STAG 200, 300, 300 Plus, 300 Premium, 4, 4 Eco, 4 Plus, XL, ISA2; KME (od kwietnia 2009): AKME, BINGO, BINGO M, BINGO S, DIEGO, DIEGO G3, NEVO – 9600 8N1
- LPGTECH TECH – TECH-100, TECH-200, TECH-300, TECH-500 i pozostałe modele – 19200 8O1
- NEVO-SKY / AGIS / OPTIMA – KME NEVO-SKY: DIRECT, MAX, SUN, JET, JET ECO; AGIS: P13, M210; ALEX OPTIMA: ECO+, PICO, NANO, EXPERT, ECO-TEC, PRO-TEC – 38400 8N1
- Nowsze sterowniki STAG – QBOX Basic, QBOX Plus, QNEXT Plus, QMAX Basic, QMAX Plus, 400 DPI, 200 GoFast – 57600 8N1
- „Inne ustawienia” bez zmian.

## 3. Podpisy zrzutów
- „Wybór sterownika”: „Wybierasz rodzinę sterownika i zatwierdzasz – aplikacja ustawia parametry transmisji.”
- „Opis rodziny” → „Pełna lista sterowników”: „Ponowne dotknięcie kafelka pokazuje wszystkie sterowniki z danej rodziny.” (alt obrazka dopasowany).
- „Inne ustawienia transmisji”: dodany opis „Ręczne ustawienie prędkości, bitów danych, parzystości i bitów stopu.”

## 4. Powtórzenia
- **PIN:** pełny opis tylko w „Zabezpieczeniach”. Cechy urządzenia: „Zabezpieczony PIN-em – Parowanie wymaga podania kodu.”
  Zrzut aplikacji: tytuł „PIN połączenia” → „Zmiana PIN-u” (żeby nie dublować tytułu z „Zabezpieczeń”), opis „Nowy kod ustawiasz na tym ekranie.”
- **„laptop, telefon lub tablet”:** zostało w nagłówku strony (i w meta description – to ten sam tekst nagłówka dla Google).
  Pozostałe miejsca → „komputer lub telefon”: krok 1 i 3, karta „Bluetooth zamiast kabla”, opis sekcji Aplikacja,
  podpis „Blokada w trakcie diagnostyki”, „PIN połączenia” w Zabezpieczeniach, „Łączność” w specyfikacji.
- **Montaż na stałe:** opis karty → „Uchwyty w obudowie pozwalają przykręcić interfejs w komorze silnika.”
  Usunąłem też to samo zdanie „Interfejs można zamontować na stałe.” z akapitu pod nagłówkiem „Mały moduł Bluetooth.” (było dublem karty).
- **Kontakt:** została sekcja „Kontakt” (przycisk e-mail) + adres w stopce. Usunięta karta „Kontakt” obok listy bezpieczeństwa
  (lista bezpieczeństwa zajmuje teraz pełną szerokość).

## 5. Aplikacja – pobieranie
- Sekcja „Aplikacja – pobieranie” z przyciskiem „Wkrótce” usunięta w całości (nic do niej nie linkowało).
- W sekcji „Aplikacja Android” dopisane: „Aplikacja jest dołączona do zestawu.”

## Czego nie ruszałem
- Obrazki (żaden plik w `assets/`), strona ioConnect6, strona główna, `site.js`, skrypty i pliki budowania.
- Nieużywane już na tej stronie reguły CSS (`.maker-card`, `.info-layout`, `.button.is-disabled`) zostawiłem – są w wspólnym arkuszu, nie szkodzą.
