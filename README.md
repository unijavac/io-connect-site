# io-connect.pl — strona www

Statyczna strona (czysty HTML + wspólne `style.css` i `site.js`), hostowana na GitHub Pages (domena w `CNAME`).

## Struktura

| Ścieżka | Zawartość |
|---|---|
| `index.html` | Strona główna io-connect: wprowadzenie i kafelki produktów. Stare kotwice (`#urzadzenie`, `#mozliwosci`, `#aplikacja`, `#start`, `#jak-zaczac`, `#pobierz`) są przekierowywane skryptem do `/ioconnect6/`. |
| `ioconnect6/index.html` | Strona produktu ioConnect6 (sterownik Wi‑Fi). |
| `pobierz/index.html` | Pobieranie aplikacji ioConnect6 (APK z GitHub Releases). Adres bez zmian. |
| `lpg-universal/index.html` | Strona produktu LPG Universal (bezprzewodowy interfejs diagnostyczny LPG). |
| `docs/` | Instrukcja ioConnect6 (PDF). Adres bez zmian. |
| `assets/` | Zdjęcia i ikony; `assets/lpg-universal/` — zdjęcia LPG Universal. |
| `style.css`, `site.js` | Wspólne style i skrypt (wersja aplikacji ioConnect6 z GitHub API — tylko tam, gdzie jest wyświetlana). |
| `404.html` | Strona błędu z linkiem do strony głównej (ścieżki bezwzględne, bo GitHub Pages podaje ją pod dowolnym adresem). |
| `robots.txt` | Zezwala na indeksowanie. |

Podgląd lokalny: `python3 -m http.server` w katalogu repozytorium, potem http://localhost:8000/.
