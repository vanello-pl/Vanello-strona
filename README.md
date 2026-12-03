# vanello.pl

Strona internetowa Vanello. Czysty HTML, CSS i JavaScript, bez narzędzi do budowania.

## Pliki

- `index.html` – strona główna (przełącznik problemów, kalkulator wdrożenia, formularz)
- `polityka-prywatnosci.html` – polityka prywatności
- `favicon.svg` – ikona strony
- `assets/fonts.css`, `fonts/` – czcionki Inter i Space Grotesk (licencja SIL Open Font License 1.1), ładowane z własnego serwera, bez Google Fonts
- `CNAME` – domena dla GitHub Pages

## Do uzupełnienia

- Dane Pavoncelli w stopce obu stron: `[forma prawna, adres, NIP]`
- Formularz: w `index.html` ustaw `FORM_ENDPOINT` (np. Formspree, Web3Forms albo funkcja w Google Cloud). Dopóki jest pusty, formularz otwiera program pocztowy z wiadomością na kontakt@vanello.pl. Po dodaniu usługi dopisz jej dostawcę w polityce prywatności.
- Ceny w kalkulatorze: stałe `PRICE_START`, `PRICE_MODULE`, `PRICE_CONNECTION` w `index.html`.

## Podgląd lokalnie

```
python3 -m http.server 8000
```

i otwórz http://localhost:8000.
