---
name: wakacje-zus-wniosek
description: Składa wniosek RWS o wakacje składkowe ZUS w eZUS: sam zbiera dane (poprzednie wnioski, SUDOP, CEIDG, klucze GUS), proponuje odpowiedzi do potwierdzenia, wypełnia kreator do podsumowania, podpis oddaje użytkownikowi.
---

# Wakacje składkowe ZUS – złożenie wniosku RWS

Zasada działania: **wszystko, co da się ustalić samodzielnie (eZUS, CEIDG,
GUS, SUDOP, poprzednie wnioski), ustalasz sam. Użytkownikowi przedstawiasz
propozycje odpowiedzi ze źródłem do potwierdzenia lub poprawki; otwarte
pytanie zadajesz tylko wtedy, gdy nie ma żadnego źródła.** Nie zgadujesz.
Potem wypełniasz kreator bez zatrzymywania się, aż do podsumowania.
Podpis i wysyłkę wykonuje użytkownik.

Flow przeklikany na żywo w listopadzie 2026 r. (formularz RWS 3.0).

## Zasady bezpieczeństwa (obowiązkowe)

- **Logowanie robi użytkownik** (login/hasło, login.gov.pl, Profil Zaufany,
  bankowość, aplikacja mobilna ZUS). Ty otwierasz stronę logowania i czekasz.
- **Podpis i wysyłkę robi użytkownik.** Nie klikasz „Podpisz i wyślij” –
  kończysz na podsumowaniu (krok 10) i oddajesz sterowanie.
- Oświadczenia we wniosku składa się pod rygorem odpowiedzialności karnej.
  Każda odpowiedź – z rejestru, z poprzedniego wniosku czy od Ciebie jako
  propozycja – musi zostać **potwierdzona przez użytkownika** przed wypełnieniem.
  Nie wpisuj niczego, czego nie masz ze źródła albo od użytkownika (żadnych
  wymyślonych kwot, kodów, TAK/NIE – nawet żeby „przejść dalej”).
- **Prywatność: w eZUS zero zrzutów ekranu.** Obowiązuje sekcja „Prywatność
  w eZUS” niżej – bez wyjątków, także gdy coś nie działa.
- Pobieranie plików: tylko pliki potrzebne do wniosku, po poinformowaniu
  użytkownika, co pobierasz.
- Wgrywanie załączników: pobrane pliki lądują w folderze Pobrane użytkownika.
  Jeśli Twoje narzędzia nie potrafią wgrać pliku z dysku użytkownika do pola
  pliku (np. Claude in Chrome wgrywa tylko pliki załączone w czacie), poproś
  użytkownika, żeby w kroku 9 sam przeciągnął pliki albo załączył je w czacie –
  albo zaproponuj ścieżkę „oświadczenie” (kwota z SUDOP, bez załączników).
- Cookies → „Odrzuć opcjonalne”.

## Prywatność w eZUS – zero zrzutów ekranu (obowiązkowe)

eZUS pokazuje PESEL, serię i numer dowodu, adres i telefon (Dane płatnika,
krok 2 kreatora, podsumowanie, podglądy wniosków i pism ZUS, pliki PDF).
Wszystko, co trafia na zrzut ekranu albo do odczytu strony, trafia do rozmowy
z modelem, czyli na serwery dostawcy. Dlatego na każdej stronie w domenie
`zus.pl`:

- **Nie rób zrzutów ekranu** (`screenshot`, `zoom`) – nigdy, nawet „na
  chwilę” i nawet gdy coś nie działa.
- **Nie używaj narzędzi czytających całą stronę:** `get_page_text`,
  `read_page`, `find`. Nie klikaj po współrzędnych (wymagają zrzutu).
- Czytasz i klikasz **wyłącznie skryptem na stronie** (`javascript_tool`).
  Skrypt zwraca tylko potrzebne elementy, a każdy zwracany tekst przechodzi
  przez `san()` – maskowanie dzieje się w przeglądarce, więc PESEL i numer
  dowodu nie opuszczają komputera użytkownika.
- Czekaj w skrypcie (`await new Promise(r => setTimeout(r, 1500))`), a nie
  akcją `wait`.
- **PESEL nie jest potrzebny** – kreator sam podstawia dane płatnika. Nie
  pytaj o PESEL ani numer dowodu i nie przyjmuj ich w czacie.
- Zanim otworzysz eZUS, uzyskaj zgodę użytkownika (karta niżej).
- Od pierwszego ekranu zus.pl rozmywaj pola z danymi wrażliwymi – robi to
  instalacja funkcji pomocniczych (`window.wz`, niżej). Gdyby mimo wszystko
  powstał zrzut, te pola będą nieczytelne.
- Jeśli kroku nie da się zrobić skryptem – nie rób zrzutu. Opisz użytkownikowi,
  co ma kliknąć, i poczekaj, aż napisze, że zrobił.
- **Użytkownik sam prosi o zrzut ekranu na zus.pl:** sprawdź, że `window.wz`
  jest zainstalowane (rozmywanie działa), powiedz, że zrzut trafi do rozmowy
  i co na nim będzie widać (np. imię, nazwisko, NIP; PESEL i dowód rozmyte),
  i zrób go dopiero po jego „tak”. Nigdy na ekranach z listy „Ekrany zakazane”
  – tam zaproponuj opis tekstowy.
- Na stronach publicznych (CEIDG, GUS, SUDOP) te ograniczenia nie obowiązują.

**Zgoda na start (obowiązkowa).** Zanim otworzysz jakąkolwiek stronę zus.pl,
pokaż użytkownikowi kartę z wyborem (narzędzie do pytań z opcjami, jeśli je
masz; jeśli nie – zwykła wiadomość) i poczekaj na odpowiedź. Treść:

> W eZUS są Twój PESEL, numer dowodu, adres i telefon. Nie robię tam zrzutów
> ekranu. Czytam stronę skryptem, który maskuje te dane w Twojej przeglądarce,
> a pola z nimi rozmywam na ekranie. To, co odczytam (NIP, statusy i odpowiedzi
> z wniosków, kwoty), trafia do rozmowy, czyli na serwery Anthropic.
> To zasady, których się trzymam, a nie blokada techniczna. Jeśli chcesz
> kontrolować każdy krok, włącz w Claude in Chrome tryb „Manually approve”
> i odmów, gdyby pojawiła się prośba o zrzut ekranu na zus.pl.
> Najbezpieczniej uruchom mnie z Claude Code albo aplikacji Claude, a nie
> z panelu bocznego Chrome – panel boczny może sam robić zrzut aktywnej karty.

Opcje: **„Rozumiem, działaj”** / **„Przerwij”**. Bez „Rozumiem, działaj”
nie otwieraj eZUS. „Przerwij” → zakończ i nic nie rób w eZUS.

Jeśli rozmowa już toczy się w panelu bocznym Chrome, dopisz do karty:
„Rozmawiamy w panelu bocznym Chrome, który może sam robić zrzut aktywnej
karty. Bezpieczniej przerwać i uruchomić mnie z aplikacji Claude albo Claude
Code. Możesz też kontynuować tutaj – na własną odpowiedzialność.”

**Ekrany zakazane w eZUS.** Poniższych ekranów nie otwierasz. Jeśli flow
musi przez któryś przejść, czytasz z niego tylko to, co podano:
- „Dane płatnika”, „Mój profil” i dane konta z menu użytkownika – nie
  otwieraj w ogóle;
- kafel „Konto płatnika” na wyborze konta – tylko NIP przez `san()`;
- krok 2 kreatora (`dane-platnika`) – nic, tylko klik **Dalej**;
- krok 10 kreatora (`podsumowanie`) i podgląd wniosku na stronie sprawy –
  tylko sekcje z odpowiedziami przez `san()`, nigdy sekcja z danymi płatnika
  lub wnioskodawcy;
- „Podgląd dokumentu” i pisma ZUS – tylko zdanie z kwotą z sekcji D
  zaświadczenia (skrypt z dopasowaniem, nic więcej);
- pliki pobrane z eZUS (PDF, XML, ZIP) – nie otwieraj ich i nie czytaj;
  pobierasz je tylko dla użytkownika.

**Funkcje pomocnicze – instalujesz raz na załadowanie strony.** Zainstaluj je
skryptem na pierwszym ekranie zus.pl (strona logowania) i ponownie po każdym
pełnym przeładowaniu strony (np. przekierowanie po zalogowaniu). Instalacja od
razu włącza rozmywanie danych wrażliwych na ekranie, które działa potem przy
każdej zmianie widoku (SPA). Rozmycie zmienia tylko wygląd – wartości pól
zostają bez zmian.

```js
window.wz ||= (() => {
  const san = s => String(s ?? '')
    .replace(/\b\d{11}\b/g, '[PESEL]')
    .replace(/\b[A-Z]{3}\s?\d{6}\b/g, '[DOWÓD]')
    .replace(/(?:\+48[\s-]?)?\b\d{3}[\s-]?\d{3}[\s-]?\d{3}\b/g, '[TEL]');
  const vis = e => !!(e.offsetWidth || e.offsetHeight || e.getClientRects().length);
  const byText = (t, sel = 'button, a, label, li, [role=button], [role=option], [role=menuitem], [role=tab], [role=link], mat-option') =>
    [...document.querySelectorAll(sel)].filter(vis)
      .find(e => [e.innerText, e.getAttribute('aria-label'), e.title].some(x => (x || '').trim() === t));
  const sleep = ms => new Promise(r => setTimeout(r, ms));
  const setVal = (el, v) => {
    Object.getOwnPropertyDescriptor(Object.getPrototypeOf(el), 'value').set.call(el, v);
    ['input', 'change', 'blur'].forEach(ev => el.dispatchEvent(new Event(ev, { bubbles: true })));
  };
  const clickLater = (el, ms = 50) => { setTimeout(() => el.click(), ms); return 'klik'; };
  const RX = /\b\d{11}\b|\b[A-Z]{3}\s?\d{6}\b/;
  const LBL = /PESEL|dow[oó]d|seria|numer dokumentu|telefon/i;
  const maskRun = () => {
    const w = document.createTreeWalker(document.body, NodeFilter.SHOW_TEXT);
    for (let n; (n = w.nextNode());)
      if (RX.test(n.nodeValue) && n.parentElement) n.parentElement.classList.add('wz-blur');
    document.querySelectorAll('input, textarea').forEach(i => {
      const l = i.labels?.[0]?.innerText || i.getAttribute('aria-label') || i.name || i.id || '';
      if (RX.test(i.value) || LBL.test(l)) i.classList.add('wz-blur');
    });
  };
  const st = document.createElement('style');
  st.textContent = '.wz-blur{filter:blur(8px)!important}';
  document.head.appendChild(st);
  let t = 0;
  new MutationObserver(() => { clearTimeout(t); t = setTimeout(maskRun, 100); })
    .observe(document.body, { childList: true, subtree: true, characterData: true });
  maskRun();
  return { san, vis, byText, sleep, setVal, clickLater, maskRun };
})();
'wz gotowe'
```

Każdy kolejny skrypt w eZUS zaczynasz od:

```js
if (!window.wz) throw new Error('brak wz – zainstaluj funkcje pomocnicze');
const { san, vis, byText, sleep, setVal, clickLater } = window.wz;
```

Błąd „brak wz” = strona się przeładowała → zainstaluj ponownie i powtórz skrypt.

**Format wyniku skryptu.** Wszystko, co zwracasz, przechodzi przez `san()`.
Zwracaj `JSON.stringify(...)` albo linie `klucz: wartość`. Nigdy
`klucz=wartość` ani surowego CSV/formularza – narzędzie blokuje taki wynik
(`[BLOCKED: Cookie/query string data]`). Większe dane trzymaj w `window`
i zwracaj tylko potrzebne kawałki.

Typowe użycia:
- **Gdzie jestem:** `[location.pathname, ...[...document.querySelectorAll('h1,h2,h3')].filter(vis).map(e => san(e.innerText.trim()))].join(' | ')`.
- **Co da się kliknąć:** lista widocznych `button, a, label, [role=button],
  [role=tab], [role=combobox]` z `main` i menu bocznego – tylko
  `san(innerText || aria-label).slice(0, 80)`, bez wartości pól formularza.
  Pozycje lewego menu („Sprawy płatnika”, „Według tematyki”) nie mają
  widocznego tekstu, tylko `aria-label` – `byText` sprawdza też `aria-label`.
- **Kliknięcie:** `const el = byText('Dalej'); el ? clickLater(el) : 'brak'`.
  Klik jest zawsze ostatnią rzeczą w skrypcie, a wynik czytasz w **osobnym**
  wywołaniu, zaczynając od `await sleep(1500)`. Klik i czekanie na wynik
  w jednym wywołaniu wywala narzędzie („javascript_tool failed in the
  extension”). Ten błąd zdarza się też przy samym odczycie, gdy widok się
  przeładowuje – odczekaj 1–2 s i powtórz raz.
- **Listy i menu:** kategorie w „Zobacz więcej (N)” to `li[role=option]`;
  pozycje menu ⋮ przy wierszu to `li` (klasa `eds-action-list-item`) –
  `byText('Zobacz szczegóły', 'li')`. Drugi klik ⋮ zamyka menu, więc przed
  kliknięciem sprawdź, czy menu nie jest już otwarte.
- **Radio i checkboxy** – klikaj ich etykiety. **Combobox** – kliknij element
  `[role=combobox]`, w następnym wywołaniu kliknij opcję `byText('2007')`.
- **Wpisanie wartości:** `setVal(pole, '856.31')`, w następnym wywołaniu
  odczytaj `san(pole.value)` i porównaj. Jeśli formularz nie przyjął wartości:
  skrypt robi `pole.focus()` i zwraca `document.activeElement === pole`.
  Akcję `type` (bez zrzutu) wykonaj **tylko** po wyniku `true` – inaczej tekst
  trafi w nieznane miejsce. Potem ponowny odczyt. Pole kwoty w kroku 4:
  `input[aria-label="Łączna wartość pomocy w euro"]`.
- **Błędy w skrypcie:** owijaj treść w
  `try { ... } catch (e) { 'błąd: ' + san(e.message) }`. Bez tego narzędzie pokazuje
  tylko „failed in the extension” i nie wiadomo, co poszło nie tak.
- **Komunikaty walidacji:** odczytaj widoczne `mat-error, [role=alert],
  .error` przez `san()`.

## Tryb testowy
Jeśli użytkownik wprost prosi o test skilla („przejdź na próbę”, „nie wysyłaj”):
przejdź wszystkie fazy jak zwykle, także gdy faza 1b daje STOP (poinformuj
o tym, ale kontynuuj), zatrzymaj się na podsumowaniu i na końcu zaproponuj
usunięcie szkicu z Robocze (najpierw sprawdź, że szkic istnieje – faza 4, pkt 5). Nie wpisuj fikcyjnych odpowiedzi w oświadczeniach.

## Pułapki techniczne eZUS

- eZUS to SPA: **po zalogowaniu nie wpisuj adresów URL i nie przeładowuj karty**
  – to wylogowuje. Tylko klikanie. Dlatego strony publiczne (CEIDG, GUS, SUDOP)
  otwierasz w **jednej dodatkowej karcie** – wspólnej dla wszystkich trzech –
  i zamykasz ją po fazie 1. To jedyny wyjątek od pracy w karcie użytkownika;
  powiedz mu jednym zdaniem, że ją otwierasz.
- Linki menu nie mają `href` – szukaj elementów skryptem po tekście/roli
  (`byText`).
- Radiobuttony są ukryte – klikaj ich **etykiety**. Szybciej: na krokach 6–8
  kliknij skryptem wszystkie etykiety o tekście `NIE` w `main` i sprawdź, że
  liczba zaznaczonych radio = liczba pytań (krok 6: 5, krok 7: 4, krok 8: 2)
  **i że każde zaznaczone to „NIE”**:
  `[...document.querySelectorAll('main input[type=radio]:checked')].map(r => (r.labels?.[0]?.innerText || '').trim())`.
  Rób tak tylko, gdy wszystkie odpowiedzi na danym kroku to NIE.
- Stopka kreatora (Anuluj, Zapisz i zamknij, Wstecz, Dalej / Podpisz i wyślij)
  jest przyklejona do dołu; lokalizuj przyciski po nazwie, nie po współrzędnych.
- **Kreator sam zapisuje szkic** po przejściu kroków. „Anuluj” → „Zakończ bez
  zapisywania zmian” → „Zakończ” i tak zostawia sprawę w Sprawy płatnika →
  Według statusu → **Robocze** („Roboczy (gotowy do podpisu i wysyłki)”).
  Istnienie szkicu sygnalizuje też żółty baner na górze: „Masz niewysłane
  dokumenty – N. Przejdź do szczegółów”. Baner liczy **wszystkie** szkice,
  nie tylko RWS.
  Szkic usuwa się przez ⋮ → **Usuń** (trwałe – tylko za zgodą użytkownika).
  Inne opcje tego menu: Podpisz i wyślij, Zobacz szczegóły, Edytuj, Dodaj
  załącznik, Pobierz PDF, Pobierz XML.
- Podgląd złożonego wniosku na stronie sprawy pokazuje pełną treść odpowiedzi
  – to Twoje źródło referencyjne. Formularz się zmienia (np. starszy RWS miał
  4 pytania w „działalności gospodarczej”, RWS 3.0 ma 2) – dopasowuj odpowiedzi
  **po treści pytania**, nie po pozycji. Pytanie bez odpowiednika we wzorze
  = brakująca informacja → zapytaj.

---

## FAZA 0 – logowanie

0. Jeśli karta użytkownika jest już w eZUS po zalogowaniu, **nie otwieraj
   strony logowania** (wyjście z eZUS potrafi wylogować) – zainstaluj
   `window.wz` i przejdź do kroku 3.
1. Otwórz `https://www.zus.pl/portal/logowanie.npi`, zainstaluj funkcje
   pomocnicze (`window.wz`), cookies → „Odrzuć opcjonalne” (skryptem, bez zrzutu).
2. Poproś użytkownika o zalogowanie i poczekaj, aż napisze, że jest
   zalogowany. Po logowaniu strona przeładowuje się w całości – zainstaluj
   `window.wz` ponownie.
3. „Wybierz konto w ZUS” → kafel **Konto płatnika** (skryptem). Pod kaflem
   jest NIP – skrypt ma zwrócić **wyłącznie** NIP, a nie tekst kafla (w kaflu
   jest też imię i nazwisko): `(kafel.innerText.match(/\b\d{10}\b|\b\d{3}-\d{3}-\d{2}-\d{2}\b/) || [])[0]`.
   Kafel: `[...document.querySelectorAll('[role=link]')].find(e => e.innerText.trim().startsWith('Konto płatnika'))`.
   Kafle nie leżą w `main`, a `byText` ich nie znajdzie (tekst kafla to nazwa
   + dane pod nią). Nie listuj wszystkich kafli – „Konto indywidualne” pokazuje PESEL.
   Nie wyszło → poproś użytkownika o NIP (to dana publiczna, jest w CEIDG).

## FAZA 1 – rozpoznanie (bez pytań)

### 1a. Ustal docelowy miesiąc
Kreator zawsze ustawia okres = **bieżący miesiąc + 1** (nie da się zmienić),
bo wniosek składa się w miesiącu poprzedzającym miesiąc zwolnienia.
Rok docelowy **R** = rok tego miesiąca (w grudniu to już rok następny!).
Jeśli użytkownik chce innego miesiąca – powiedz, w którym miesiącu ma wrócić,
i zakończ.

### 1b. Przegląd dotychczasowych spraw RWS
Lewe menu → **Sprawy płatnika** → Według tematyki → „Zobacz więcej (N)” →
**Wakacje składkowe**. (Nie klikaj „Wakacje składkowe” na stronie głównej
płatnika – ten link prowadzi do katalogu usług, a nie do listy spraw.) Odczytaj tabelę skryptem: `innerText` komórek
`table tbody tr` przez `san()` (Etap sprawy, Data złożenia, **Okres**,
Data rozpatrzenia, Termin na uzupełnienie).

- **Jest sprawa z okresem w roku R** ze statusem „Zwolnienie przyznane” albo
  wciąż rozpatrywana → **STOP**: zwolnienie przysługuje raz w roku
  kalendarzowym. Poinformuj użytkownika (okres, status) i zakończ.
- Jest sprawa w roku R odrzucona/wycofana → nie blokuje, ale zgłoś to
  użytkownikowi i zapytaj, czy kontynuować.
- **Szkic w Robocze** (baner „Masz niewysłane dokumenty” albo Według statusu →
  Robocze): w tej wersji skilla **nie obsługujemy istniejących szkiców**.
  Poinformuj użytkownika jednym zdaniem, że istniejący szkic pomijasz
  i zakładasz nowy wniosek (kreator na to pozwala), i idź dalej.

### 1c. Wybór ścieżki
- **Ścieżka A – „składał wcześniej”**: istnieje co najmniej jedna wcześniejsza
  sprawa RWS ze statusem „Zwolnienie przyznane” (z dowolnego roku).
- **Ścieżka B – „pierwszy raz”**: brak przyznanych spraw RWS.
- Jeśli użytkownik sam na starcie powie, że chce wypełnić wniosek od zera,
  idź ścieżką B, nawet gdy ma wcześniejsze wnioski.

### 1d. Dane o firmie z CEIDG (obie ścieżki)
- NIP masz z fazy 0 (kafel Konto płatnika albo od użytkownika). **Nie otwieraj
  strony „Dane płatnika”** – pokazuje PESEL i numer dowodu, a NIP stamtąd
  nie jest potrzebny. eZUS **nie pokazuje PKD**.
- W karcie dla stron publicznych: `https://aplikacja.ceidg.gov.pl/ceidg/ceidg.public.ui/search.aspx`
  → pole NIP → Enter (albo **Szukaj**) → kliknij nazwę firmy w wynikach.
  (Przy testach nie było captchy; jeśli pojawi się – poproś użytkownika
  o jej rozwiązanie, nie obchodź jej.)
- Odczytaj **tylko te pola** – skryptem, nie `get_page_text` (zwraca całą
  stronę, razem z adresem): **Przeważająca działalność gospodarcza (kod PKD…)**
  z wersją klasyfikacji (PKD2007/PKD2025 – w nagłówku pola), **Wykonywana
  działalność gospodarcza** (wszystkie kody), **Status** (Aktywny/zawieszony),
  datę rozpoczęcia działalności, **Spółki cywilne, których wspólnikiem jest
  przedsiębiorca**:

  ```js
  const t = document.body.innerText;
  const cut = (label, n) => { const i = t.indexOf(label); return i < 0 ? '(brak)' : t.slice(i, i + n).replace(/\s+/g, ' '); };
  JSON.stringify({
    przewazajace: cut('Przeważająca działalność gospodarcza', 200),
    wykonywana: cut('Wykonywana działalność gospodarcza', 1500),
    status: cut('Status', 60),
    dataRozpoczecia: cut('Data rozpoczęcia', 80),
    spolkiCywilne: cut('Spółki cywilne', 300)
  })
  ```
  Jeśli któryś wycinek łapie coś poza danym polem, skróć go.
- Działalność zawieszona albo wykreślona → zgłoś: wnioskodawca musi być
  płatnikiem składek w chwili składania wniosku.

### 1e. Ustal kod PKD do wniosku
Wniosek pyta o PKD działalności, w związku z którą osoba podlega
ubezpieczeniom społecznym – domyślnie **przeważające PKD z CEIDG**.
- CEIDG podaje PKD2025 → wpisz je w wersji **2025**.
- CEIDG podaje PKD2007:
  - do 31.12.2026 wybierz we wniosku wersję **2007** i wpisz ten kod bez
    przeliczania – bez pytania użytkownika;
  - od 01.01.2027 obowiązuje tylko PKD 2025 → przelicz kod wg kluczy GUS.
- Jeśli CEIDG podaje PKD2007, **zawsze** sprawdź klucze przejścia dla
  wszystkich kodów z CEIDG – wynik jest potrzebny do zalecenia w fazie 5.
- Jeśli PKD z poprzedniego wniosku różni się od CEIDG – zapytaj, który jest właściwy.
- Format w polu wniosku: bez kropek, np. `6201Z` / `6210B`.

**Klucze przejścia GUS:** w karcie dla stron publicznych
`https://klasyfikacje.stat.gov.pl/Pkd2007` → zakładka **„Klucze przejścia
2007->2025”** (szukaj zakładki po tekście `2007->2025`, nie po samym „Klucze
przejścia” – jest też zakładka z kluczami 2004; wynik musi zawierać podklasy
PKD 2025) → pole **Symbol** (format `xx.xx.x`, z kropkami, np. `62.01.Z`)
→ **Szukaj** → **poczekaj, aż pojawi się „Znaleziono N rekordów”** (wynik
ładuje się z opóźnieniem; pusty odczyt = za wcześnie) → lista podklas PKD 2025.
N to liczba podklas PKD 2025. Strona jest w Vaadin – skrypt w dwóch
wywołaniach:

```js
// 1. wpisz symbol i kliknij Szukaj
const inp = [...document.querySelectorAll('vaadin-text-field')]
  .find(f => /symbol/i.test(f.label || f.getAttribute('label') || f.innerText))?.querySelector('input')
  || document.querySelector('input[id^="input-vaadin-text-field"]');
Object.getOwnPropertyDescriptor(HTMLInputElement.prototype, 'value').set.call(inp, '62.01.Z');
['input', 'change'].forEach(ev => inp.dispatchEvent(new Event(ev, { bubbles: true })));
setTimeout(() => [...document.querySelectorAll('vaadin-button, button')]
  .find(b => b.innerText.trim() === 'Szukaj')?.click(), 50);
'szukam'
```
```js
// 2. osobne wywołanie: odczyt wyniku
await new Promise(r => setTimeout(r, 2000));
const t = document.body.innerText, i = t.indexOf('Znaleziono');
i < 0 ? 'jeszcze nie – powtórz za chwilę' : t.slice(i, i + 3000)
```
Przy wielu podklasach (np. 63.11.Z ma 6) wycinek musi być długi – sprawdź,
że liczba podklas w odczycie = N.
- 1 podklasa → użyj jej bez pytania.
- Kilka podklas (przejście „1 na wiele”; np. `62.01.Z` → `62.10.A` gry
  komputerowe / `62.10.B` pozostała działalność w zakresie programowania)
  → jeśli kod PKD 2025 jest potrzebny we wniosku, **zapytaj użytkownika**,
  pokazując nazwy podklas; w fazie 5 przedstaw jako wybór do zrobienia w CEIDG.

### 1f. Tylko ścieżka A – referencja z poprzedniego wniosku
1. Otwórz **najnowszą przyznaną** sprawę (⋮ → Zobacz szczegóły). Podgląd
   wniosku na dole strony zawiera też dane osobowe – czytaj go **tylko
   skryptem przez `san()`**, i tylko sekcje z odpowiedziami (pomiń sekcję
   danych płatnika). Wypisz odpowiedzi: wielkość podmiotu, PKD (z wersją),
   oświadczenie de minimis, powiązania (a–e), powstanie podmiotu (4 pytania),
   działalność ryby/rolnictwo.
2. **De minimis**: każde przyznane wcześniej zwolnienie RWS to pomoc de minimis,
   ale liczy się tylko pomoc z **ostatnich 3 lat**. Odpowiedź ustalasz z SUDOP
   (faza 1g), nie ze wzoru: jest w SUDOP pomoc z okna 3 lat → **„korzystałem”**
   (nawet jeśli we wzorze było „nie korzystałem” – tak jest w pierwszym
   wniosku); brak → „nie korzystałem” (do potwierdzenia przez użytkownika).
3. Zaświadczenia de minimis (tylko jeśli użytkownik wybierze ścieżkę
   „zaświadczenia”): w każdej sprawie RWS przyznanej w ostatnich 3 latach →
   Odpowiedzi z ZUS → odpowiedź z plikami (⋮ → Zobacz szczegóły) →
   **Pobierz plik Zaświadczenie_rws-r-zasw.pdf** (szczegóły: skill
   `wakacje-zus-pobierz`, kroki 5–7). Kwota jest w zaświadczeniu na stronie 2,
   sekcja **D**: „…o wartości brutto X zł, stanowiącej równowartość Y euro…”.
   Podglądu dokumentu nie oglądaj (są w nim dane osobowe). Kwotę bierz z SUDOP;
   do kontroli krzyżowej użyj skryptu, który zwraca tylko dopasowanie tego
   zdania z tekstu podglądu, albo poproś użytkownika o przepisanie kwoty z PDF.

### 1g. Pomoc de minimis z SUDOP (obie ścieżki)
SUDOP (UOKiK) to publiczna baza udzielonej pomocy publicznej. Pokazuje m.in.
każde zwolnienie RWS (ZUS raportuje je jako de minimis) i każdą inną pomoc
de minimis – z wartością w EUR, organem, klasą PKD i wielkością beneficjenta.

1. W karcie dla stron publicznych: `https://sudop.uokik.gov.pl/search/aidBeneficiary`
   (baner cookies → „Zamknij”).
2. **Najpierw „3 lata wstecz”** (ustawia daty Od/Do), **dopiero potem NIP** –
   kliknięcie „3 lata wstecz” odświeża formularz i czyści pole NIP.
   Pole NIP ma maskę: akcje `type` i `key` nie działają. Ustaw je skryptem na
   `input[id$="beneficiaryNipInput:mask"]` (setter wartości + zdarzenia
   `input`, `change`, `blur`). Identyfikatory `j_idt…` się zmieniają – pola
   szukaj po końcówce id, a link „Wyszukaj według wybranych kryteriów” po tekście.
3. Nie polegaj na checkboxie „tylko de minimis” (nie zmienia stanu) – filtruj
   wyniki po kolumnie „Przeznaczenie pomocy”.
4. **„Wyszukaj według wybranych kryteriów”** NIE pokazuje wyników na stronie
   – pobiera plik (PDF/CSV). Żeby odczytać wynik bez pobierania, wyślij ten sam
   formularz skryptem na stronie: ustaw select formatu na `CSV`, zbuduj
   `FormData` z formularza, dodaj parametr `<id linku Wyszukaj>=<id linku
   Wyszukaj>` (formularz JSF/PrimeFaces), `fetch(form.action, {method:'POST',
   body: URLSearchParams})`, zdekoduj jako `windows-1250`. Odpowiedź:
   `text/csv`, separator `;`. Zapisz ją w `window.__sudopCsv` i w **osobnym**
   wywołaniu zwróć tylko potrzebne kolumny jako JSON – zwrócenie surowego CSV
   narzędzie blokuje (`[BLOCKED: Cookie/query string data]`).
   Alternatywa bez skryptu: format CSV → „Wyszukaj…” → poproś użytkownika
   o załączenie pobranego pliku w czacie.
5. CSV: wiersz 2 = zakres dat; wiersz 3 = nagłówki; od wiersza 4 – jedna
   pomoc na wiersz. Kolumny: **Dzień udzielenia pomocy**, **Nazwa podmiotu
   udzielającego pomocy**, **Wartość pomocy brutto [EURO]**, **Przeznaczenie
   pomocy** („e2 pomoc de minimis…”), **Klasa PKD**, **Wersja PKD**,
   **Wielkość beneficjenta** (np. „mikroprzedsiębiorstwo”). Wiersz RWS:
   organ „Prezes Zakładu Ubezpieczeń Społecznych”, forma „A2.5 zwolnienie
   z opłaty”. „Pobierz nazwę” dla JDG może zostawić nazwę pustą – to nie przeszkadza.
   **Kwoty – pułapka:** CSV ma trzy kolumny z kwotami: „Wartość nominalna
   pomocy [PLN]”, „Wartość pomocy brutto [PLN]” i „Wartość pomocy brutto
   [EURO]”. Wybieraj kolumnę **po nazwie nagłówka** (szukaj `EURO` w wierszu 3),
   nigdy po numerze kolumny. Nagłówki porównuj **dokładnie**, nie przez
   „zawiera” – np. są dwie kolumny „Wielkość beneficjenta”: z kodem (`0`)
   i z tekstem; potrzebna jest ta z tekstem. Kontrola sensu: EUR ≈ PLN / 4 w tym samym wierszu –
   jeśli EUR ≈ PLN, wziąłeś złą kolumnę. Dla wierszy RWS sprawdź krzyżowo:
   PLN = suma składek finansowanych z budżetu państwa ze strony sprawy w eZUS,
   EUR = kwota „…stanowiącej równowartość Y euro” z sekcji D zaświadczenia.
6. Wykorzystanie:
   - suma kolumny EURO = kwota do pola „Łączna wartość pomocy w euro”
     (ścieżka „oświadczenie”) – po kontroli sensu powyżej;
   - wiersze spoza ZUS = **inna pomoc de minimis** – pokaż je użytkownikowi;
   - „Wielkość beneficjenta” = źródło propozycji wielkości podmiotu;
   - ścieżka B: jeśli SUDOP coś pokazuje → „korzystałem”;
   - pusta lista nie dowodzi braku pomocy – i tak poproś o potwierdzenie.
   Jeśli SUDOP nie działa / żąda captchy – pomiń i zapytaj w fazie 2.

### 1h. Propozycje odpowiedzi ze źródeł (obie ścieżki)
Dla każdego pytania przygotuj **propozycję + źródło**:
- **Wielkość podmiotu** → „Wielkość beneficjenta” z SUDOP (ścieżka A: też wzór).
- **Rolnictwo / rybołówstwo** → kody PKD z CEIDG: jeśli żaden nie należy do
  sekcji A (działy 01–03), propozycja „NIE (wg PKD w CEIDG)”.
- **Powiązania z innymi przedsiębiorcami** → CEIDG: JDG (osoba fizyczna) bez
  wpisów w „Spółki cywilne…” → propozycja „NIE (wg CEIDG)”. Wspólnik spółki
  cywilnej → brak propozycji, zapytaj otwarcie.
- **Powstanie podmiotu w ostatnich 3 latach** → JDG z datą rozpoczęcia w CEIDG
  → propozycja „NIE (wg CEIDG)”.
- **Inna pomoc de minimis** → SUDOP.
Rejestry nie rozstrzygają tych odpowiedzi do końca (to oświadczenia), więc
każda propozycja wymaga potwierdzenia użytkownika.

## FAZA 2 – jedno pytanie zbiorcze do użytkownika

Wyślij **jedną** wiadomość: co ustaliłeś (ze źródłami) + propozycje do
potwierdzenia + tylko te pytania, na które nie ma żadnego źródła.
Forma każdej pozycji: **„proponuję X (źródło: Y) – potwierdź albo popraw”**.

### Ścieżka A – szablon
> Za [MM.RRRR] możesz złożyć wniosek – w [R] nie masz jeszcze zwolnienia.
> [Jeśli jest szkic: „W Robocze masz niewysłany szkic RWS – pomijam go i zakładam
> nowy wniosek.”]
> Ostatnio składałeś RWS za [okres] (przyznane). Wypełnię wniosek tak samo:
> [wielkość z wzoru]; PKD [kod, wersja – z CEIDG]; powiązania: [z wzoru];
> powstanie podmiotu: [z wzoru]; ryby/rolnictwo: [z wzoru].
> (Wartości w nawiasach zawsze z faktycznego wzoru – nigdy z tego przykładu.)
> De minimis = **„korzystałem”**, bo w ostatnich 3 latach masz pomoc
> de minimis (w tym poprzednie wakacje). W SUDOP: [lista: data, organ,
> kwota EUR (kwota PLN dla kontroli); suma EUR].
> Potwierdzenie pomocy: (a) oświadczenie z kwotą [suma] EUR – wypełnię sam;
> (b) zaświadczenia – pobiorę je, ale w kroku 9 wgrasz je sam.
> Potwierdź:
> 1. „tak samo” / „zmieniło się X” / „od nowa”?
> 2. Czy poza tym, co widać w SUDOP, była inna pomoc de minimis w ostatnich 3 latach?
> 3. Czy spełniasz warunki wakacji składkowych? Nie ma ich w formularzu –
>    ZUS sprawdza je sam, ale niespełnienie oznacza odmowę: w miesiącu przed
>    złożeniem wniosku najwyżej 10 zgłoszonych ubezpieczonych (z Tobą);
>    przychód w jednym z 2 ostatnich lat ≤ równowartość 2 mln EUR (albo brak
>    przychodu); brak działalności na rzecz byłego pracodawcy, u którego
>    w roku rozpoczęcia działalności lub roku wcześniejszym wykonywałeś te same
>    czynności na etacie.
> [+ tylko jeśli dotyczy: wybór podklasy PKD przy przejściu 1-na-wiele]

Odpowiedź użytkownika:
- **„tak samo”** → wzór (de minimis wg SUDOP) → FAZA 3 bez dalszych pytań;
- **„zmieniło się X”** → pytasz tylko o zmienione elementy → FAZA 3;
- **„od nowa”** → ścieżka B. Dane z rejestrów (CEIDG, GUS, SUDOP) zostają
  i nadal służą jako propozycje. **Nie pokazuj odpowiedzi z poprzedniego
  wniosku jako podpowiedzi**, chyba że użytkownik sam o nie poprosi.

### Ścieżka B – propozycje z wyjaśnieniami
Dla każdej pozycji: propozycja ze źródłem (faza 1h) + 1–2 zdania wyjaśnienia
pojęcia i link do źródła, np. artykuł ZUS „Zwolnienie z opłacenia składek
ZUS – wakacje składkowe” (zus.pl), instrukcja wypełniania RWS od ZUS (PDF na
zus.pl), poradnik ifirma „Jak wypełnić wniosek o wakacje składkowe RWS”.
1. **Wielkość podmiotu** – mikro: < 10 osób i obrót lub suma bilansowa
   ≤ 2 mln EUR; mały: < 50 osób, ≤ 10 mln EUR; średni: < 250 osób, obrót
   ≤ 50 mln EUR (zał. I do rozp. KE 651/2014). Propozycja z SUDOP; brak w SUDOP
   → zapytaj otwarcie.
2. **Pomoc de minimis w ostatnich 3 latach** – pokaż wynik SUDOP; zapytaj,
   czy była inna (np. dotacja z urzędu pracy). Jeśli była: zaświadczenia czy
   oświadczenie z łączną kwotą w EUR.
3. **Powiązania** (5 pytań: większość głosów; powoływanie zarządu/rady;
   dominujący wpływ z umowy/statutu; kontrola przez porozumienie wspólników;
   pośrednio przez inną firmę) – propozycja z CEIDG.
4. **Powstanie podmiotu w ostatnich 3 latach** (połączenie, przejęcie innej
   firmy, podział, przekształcenie) – propozycja z CEIDG.
5. **Działalność** w produkcji podstawowej produktów rybołówstwa/akwakultury
   lub rolnych – propozycja z PKD w CEIDG. Przy odpowiedzi TAK kreator pyta
   dodatkowo o **rozdzielność rachunkową** (TAK/NIE + opis, jak jest
   zapewniona – odrębna ewidencja) → zapytaj użytkownika.
6. **Warunki wakacji składkowych** (jak w ścieżce A, pkt 3) – to nie są pola
   formularza; krok 4 ma tylko de minimis, sposób potwierdzenia i pole kwoty
   (pojawia się dopiero po „korzystałem” → „oświadczenie”).
7. Wybór podklasy PKD – tylko przy przejściu 1-na-wiele, gdy potrzebny kod 2025.

Użytkownik może odpowiedzieć zbiorczo („wszystko potwierdzam”). Pozycja bez
propozycji (np. wielkość bez danych w SUDOP) nie może zostać „potwierdzona”
ogólnikiem – dopytaj o nią wprost.

## FAZA 3 – wypełnienie kreatora (bez przerw)

Wejście: lewe menu → **Katalog usług** (`/ezus/obszar-platnika/katalog-uslug`)
→ pole **Wyszukaj sprawę**: `RWS` → sekcja **Wakacje składkowe** → rozwiń
„Złóż wniosek o zwolnienie z obowiązku opłacenia składek za wskazany miesiąc
(RWS)” → **Przejdź do usługi**. Kreator otwiera nowy wniosek także wtedy, gdy
w Robocze jest szkic. Ścieżka „Sprawy płatnika → Nowa sprawa → Wybierz
z katalogu usług” bywa nieklikalna ze skryptu – nie trać na nią czasu.

Adresy kroków: `/ezus/wnioski/kreatory/rws/<slug>`.

| # | Krok (slug) | Wypełnij |
|---|---|---|
| 1 | `informacje-ogolne` | Rodzaj wniosku: **Wniosek** (korekta/wycofanie – tylko na prośbę). |
| 2 | `dane-platnika` | **Nie czytaj tego kroku** (PESEL, dowód, adres, telefon). Sprawdź skryptem tylko `location.pathname` i nagłówek, kliknij **Dalej**. Jeśli eZUS zgłosi błąd walidacji – odczytaj sam komunikat przez `san()` i poproś użytkownika, żeby poprawił dane sam. |
| 3 | `tresc-wniosku` | Odczyt „Miesiąc: MM Rok: RRRR” – musi się zgadzać z fazą 1a. |
| 4 | `oswiadczenia` | De minimis: nie korzystałem / korzystałem → zaświadczenia albo oświadczenie. Pole „Łączna wartość pomocy w euro” (spinbutton): wpisz kwotę z kropką, np. `856.31` → pole pokaże `€856.31`. |
| 5 | `pomoc-de-minimis-czesc-1` | Wielkość podmiotu (etykieta, np. „mikroprzedsiębiorca”). Combobox **Wersja PKD** → opcja `2007` albo `2025`; pole „Wpisz kod PKD” → kod bez kropek (lub lupa → drzewo dział→grupa→klasa→podklasa → **Wybierz**; filtr tekstowy w modalu nie zawęża drzewa). |
| 6 | `…-czesc-2` | Powiązania a–e (5 × TAK/NIE). |
| 7 | `…-czesc-3` | Połączenie, przejęcie, podział, przekształcenie (4 × TAK/NIE). |
| 8 | `…-czesc-4` | Rybołówstwo/akwakultura, produkcja rolna (2 × TAK/NIE; przy TAK – rozdzielność rachunkowa). |
| 9 | `zalaczniki` | „Oświadczenie” / „nie korzystałem” → nic, **Dalej**. „Zaświadczenia” → pliki w polu „Kliknij tutaj, aby dodać plik” (pdf/zip/xml/jpg…, max 1 MB/plik, 5 MB łącznie); bez nich eZUS blokuje „Dalej” komunikatem „…a do wniosku nie zostały dołączone załączniki”. |
| 10 | `podsumowanie` | „Widok danych dokumentu”; przycisk w stopce zmienia się na **Podpisz i wyślij**. **STOP – faza 4.** |

Gdy na którymkolwiek ekranie pojawi się pole/pytanie, którego nie ma w tej
tabeli ani w zebranych danych – zatrzymaj się i zapytaj.

## FAZA 4 – podsumowanie i przekazanie podpisu
1. Odczytaj „Widok danych dokumentu” **skryptem przez `san()`**, tylko
   sekcje z treścią wniosku (pomiń dane płatnika), i porównaj z danymi z faz 1–2.
   Wynik narzędzia ucina się (`[TRUNCATED]`) już po ok. 1400 znakach – czytaj
   **partiami po 900 znaków** (`s.slice(0, 900)`, `s.slice(900, 1800)`, …) aż do końca
   sekcji. Porównaj **każdą** odpowiedź; nie pisz użytkownikowi, że wszystko się
   zgadza, jeśli części nie przeczytałeś.
   Bez zrzutu ekranu – dane płatnika użytkownik sprawdzi sam na ekranie.
2. Pokaż użytkownikowi zwięzłe zestawienie (okres, de minimis + kwota/załączniki,
   wielkość, PKD, odpowiedzi TAK/NIE) i napisz:
   „Sprawdź i kliknij **Podpisz i wyślij**. eZUS da do wyboru metodę podpisu:
   eZUS, podpis zaufany, kwalifikowany podpis elektroniczny albo e-dowód.
   Po podpisaniu napisz »wysłane«.”
3. Po „wysłane”: Sprawy płatnika → Według statusu → **Wysłane** – sprawdź,
   czy wniosek RWS tam jest (eZUS pokazuje też komunikat o poprawnej wysyłce).
   Przypomnij: ZUS ma **30 dni** na rozpatrzenie; decyzję i pliki pobiera skill
   `wakacje-zus-pobierz`.
4. Użytkownik rezygnuje → zostaw szkic albo (za zgodą) usuń go z Robocze.
5. Zanim zaproponujesz usunięcie szkicu (rezygnacja albo tryb testowy),
   **sprawdź, że istnieje**: Sprawy płatnika → Według statusu → Robocze →
   wiersz RWS za MM.RRRR. Nie zakładaj autozapisu w ciemno.

## FAZA 5 – zalecenia na koniec (zawsze)
- **Nieaktualne PKD w CEIDG.** Jeśli CEIDG pokazuje kody w wersji **PKD2007**,
  napisz: okres przejściowy dla PKD 2007 kończy się 31.12.2026; od 01.01.2027
  obowiązuje tylko PKD 2025, a nieprzepisane kody zostaną przeklasyfikowane
  automatycznie wg kluczy GUS. Zaleć zmianę wpisu w CEIDG (biznes.gov.pl →
  wniosek o zmianę wpisu) i podaj tabelę: kod 2007 → kod(y) 2025 z kluczy GUS.
  Przy przejściach „1 na wiele” zaznacz, że trzeba wybrać podklasę samemu,
  bo automat może wybrać nie tę.
- Jeśli wakacje zostaną przyznane: za ten miesiąc składa się DRA + dwie RCA
  (z kodem wakacji, np. 0514, i z kodem bazowym).

## Źródła do wyjaśnień dla użytkownika
- ZUS: „Zwolnienie z opłacenia składek ZUS – wakacje składkowe” (zus.pl)
  oraz instrukcja wypełniania wniosku RWS (PDF na zus.pl).
- ifirma: „Jak wypełnić wniosek o wakacje składkowe – wniosek RWS, instrukcja
  krok po kroku” (ifirma.pl/blog).
- GUS: klucze przejść PKD 2007 → PKD 2025 (klasyfikacje.stat.gov.pl/Pkd2007).
- UOKiK SUDOP: pomoc otrzymana przez beneficjenta (sudop.uokik.gov.pl/search/aidBeneficiary).
- CEIDG: publiczna wyszukiwarka wpisów (aplikacja.ceidg.gov.pl).
