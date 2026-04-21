# Time Tracker – Instrukcja wdrożenia na Androida

Prosta aplikacja PWA (Progressive Web App) do rejestrowania czasu poświęcanego na zadania. Otwierasz w przeglądarce, instalujesz na ekranie głównym, używasz jak zwykłej aplikacji. Działa też offline.

## Co jest w paczce

- `index.html` – cała aplikacja (interfejs, timer, wykresy, eksport)
- `manifest.webmanifest` – opis aplikacji dla Androida (nazwa, ikony, kolory)
- `sw.js` – "service worker", dzięki któremu aplikacja działa offline
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `icon.svg` – ikony aplikacji
- `README.md` – ten plik

Wszystkie pliki muszą trafić na serwer **jako zestaw** (razem w jednym folderze) – aplikacja ładuje manifest i service worker względem swojej lokalizacji.

## Bezpieczeństwo – dlaczego to jest bezpieczne

Ta aplikacja to "zwykła strona internetowa" uruchomiona w Chrome. Nie ma uprawnień systemowych: nie może czytać SMS-ów, kontaktów, innych aplikacji, plików poza własną przestrzenią w przeglądarce. Chrome izoluje każdą stronę w sandboxie.

- **Brak kodu natywnego** – żadnego .apk, żadnych uprawnień Androida poza aparatem (zapytasz raz i możesz odmówić).
- **Zero sieci** – po zainstalowaniu aplikacja nie wysyła żadnych danych nigdzie. Dane i zdjęcia siedzą lokalnie w pamięci przeglądarki (localStorage + IndexedDB).
- **Bez kont i logowań** – nie ma backendu, nic się nie synchronizuje automatycznie.
- **Otwarte źródła** – cały kod jest w jednym pliku `index.html`, możesz otworzyć w notatniku i przeczytać.

Jedyne uprawnienie, o które aplikacja zapyta, to **dostęp do aparatu** – i tylko wtedy, gdy naciśniesz przycisk dodawania zdjęcia. Możesz odmówić – aplikacja działa bez zdjęć.

## Co potrzebujesz

- Telefon z Androidem i przeglądarką **Chrome** (standard na Androidzie).
- Adres HTTPS, pod którym położysz pliki aplikacji. PWA wymaga HTTPS, żeby Android pozwolił zainstalować aplikację na ekranie głównym i żeby service worker działał.

Poniżej masz trzy sposoby hostingu – wybierz jeden, najwygodniejszy dla Ciebie. Wszystkie są bezpłatne i nie wymagają pomocy osób trzecich.

---

## Opcja A (rekomendowana): GitHub Pages

Za darmo, trwały adres HTTPS, instalacja raz na zawsze. Jeśli nie masz jeszcze konta GitHub, zakładasz je sama.

### Krok 1. Załóż darmowe konto GitHub

1. Wejdź na https://github.com na komputerze.
2. Kliknij **Sign up**, podaj e-mail i hasło. Wybierz darmowy plan.
3. Potwierdź e-mail.

### Krok 2. Utwórz repozytorium

1. Po zalogowaniu kliknij w prawym górnym rogu **+** → **New repository**.
2. Nazwa (**Repository name**): np. `time-tracker`.
3. Zostaw jako **Public**. To nie znaczy, że Twoje dane z aplikacji są publiczne – publiczny jest tylko kod aplikacji (który i tak jest otwarty). Wszystkie zmierzone czasy i zdjęcia są u Ciebie w telefonie, nie w repozytorium.
4. NIE zaznaczaj "Add a README" ani innych opcji.
5. Kliknij **Create repository**.

### Krok 3. Wgraj pliki

1. Na stronie nowego repozytorium kliknij **uploading an existing file** (albo **Add file → Upload files**).
2. Przeciągnij w okno wszystkie pliki z folderu `time-tracker`:
   - `index.html`
   - `manifest.webmanifest`
   - `sw.js`
   - `icon-192.png`
   - `icon-512.png`
   - `icon-maskable-512.png`
   - `icon.svg`
   - (README.md opcjonalnie)
3. Na dole kliknij **Commit changes**.

### Krok 4. Włącz GitHub Pages

1. W repozytorium wejdź w zakładkę **Settings** (góra strony).
2. W menu po lewej wybierz **Pages**.
3. W sekcji **Source** wybierz **Deploy from a branch**.
4. **Branch**: `main`, folder: `/ (root)`. Kliknij **Save**.
5. Po 30–60 sekundach odśwież stronę – na górze pojawi się zielony komunikat z adresem typu:
   ```
   https://<twoja-nazwa-uzytkownika>.github.io/time-tracker/
   ```
   To jest Twój adres aplikacji.

### Krok 5. Zainstaluj na telefonie

1. W telefonie otwórz Chrome i wejdź na adres aplikacji.
2. Po chwili Chrome pokaże baner **"Add Time Tracker to Home screen"** – stuknij.
3. Jeśli banera nie widać: menu Chrome (trzy kropki w prawym górnym) → **Add to Home screen** (albo **Install app**).
4. Potwierdź nazwę i dodaj.
5. Na ekranie głównym pojawi się ikona aplikacji. Gotowe – otwierasz i używasz jak zwykłej aplikacji.

Po pierwszym uruchomieniu aplikacja zapisuje się w pamięci Chrome i działa **offline** (również w samolocie, piwnicy czy bez zasięgu).

---

## Opcja B: Netlify Drop (bez kont, najszybciej)

1. Na komputerze skompresuj cały folder `time-tracker` do ZIP-a (lub zostaw jako folder – działa też).
2. Wejdź na https://app.netlify.com/drop
3. Przeciągnij folder / plik ZIP w okno. Netlify da Ci od razu adres typu `https://losowa-nazwa.netlify.app`.
4. **Uwaga:** bez konta Netlify deployment jest tymczasowy (zwykle ~24h). Jeśli chcesz stałego adresu – załóż darmowe konto Netlify i kliknij "Claim this site". Potem działa bezterminowo.
5. Dalej jak w kroku 5 Opcji A – otwórz adres w Chrome na telefonie i dodaj do ekranu głównego.

---

## Opcja C: Cloudflare Pages (darmowe, stałe, wymaga konta)

1. Załóż darmowe konto na https://dash.cloudflare.com
2. **Workers & Pages** → **Create** → **Pages** → **Upload assets**.
3. Podaj nazwę projektu, przeciągnij folder `time-tracker`. Deploy gotowy w ~30 sekund. Adres typu `https://time-tracker-xyz.pages.dev`.
4. Dalej jak w kroku 5 Opcji A.

---

## Jak używać aplikacji

**Timer** (ekran główny):
- Wybierz zadanie z listy.
- (Opcjonalnie) kliknij kafelek **Before**, zrób zdjęcie stanu przed.
- Stuknij **Start**. Duży zegar odlicza czas. Timer działa dalej nawet po zamknięciu aplikacji.
- (Opcjonalnie) w trakcie lub pod koniec zrób zdjęcie **After**.
- Dodaj notatkę, jeśli chcesz.
- Stuknij **Stop** – sesja zostaje zapisana z czasem, kategorią i zdjęciami.

**Tasks** – zarządzasz kategoriami i zadaniami (edycja, dodawanie, kasowanie).

**History** – wszystkie sesje, filtrowanie po dacie / kategorii / zadaniu, podgląd zdjęć.

**Stats** – wykresy: czas na zadanie, podział kategorii (kołowy), aktywność po dniach. Wybierasz okres (dziś / tydzień / miesiąc / rok / wszystko).

**Settings**:
- **Export CSV** – plik z sesjami do otwarcia w Excelu / Google Sheets.
- **Export JSON** – pełna kopia zapasowa razem ze zdjęciami (trzymaj w chmurze np. na Dysku Google jako backup).
- **Import JSON** – przywraca z kopii (np. po zmianie telefonu).
- **Erase all data** – wymaga wpisania słowa `DELETE`.

## Dobre praktyki

- **Rób backup** raz w tygodniu: Settings → Export JSON → zapisz na Dysku Google lub wyślij sobie mailem. Dane siedzą lokalnie w Chrome – jeśli wyczyścisz dane Chrome albo zgubisz telefon, bez backupu znikną.
- **Zdjęcia w backupie** zajmują miejsce. Jeżeli JSON zrobi się ciężki, możesz raz na jakiś czas usuwać stare sesje ze zdjęciami i zaczynać nowy "cykl".
- Jeśli aplikacja na telefonie nie odświeża się po zmianie plików – wejdź w Chrome → Ustawienia → Privacy → Clear browsing data → tylko dla tej strony (lub odinstaluj PWA i zainstaluj ponownie).

## Rozwiązywanie problemów

**"Add to Home screen" się nie pokazuje** – sprawdź, czy adres jest na HTTPS (zielona kłódka), czy wszystkie pliki się wczytały (otwórz adres na komputerze i kliknij F12 → Console – nie powinno być czerwonych błędów). Hosting przez `file://` z komputera nie zadziała jako PWA.

**Aparat nie działa** – Chrome pyta o uprawnienie raz. Jeśli odmówiłaś, wejdź w ustawienia Chrome → Uprawnienia witryny → Aparat → zezwól dla tej strony.

**Chcę przenieść dane na nowy telefon** – na starym: Settings → Export JSON. Na nowym zainstaluj aplikację z tego samego adresu, potem Settings → Import JSON.

---

Wszystko działa lokalnie. Powodzenia!
