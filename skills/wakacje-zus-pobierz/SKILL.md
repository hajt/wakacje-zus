---
name: wakacje-zus-pobierz
description: Sprawdza status wniosku o wakacje składkowe (RWS) w eZUS i pobiera odpowiedź ZUS. Użyj, gdy użytkownik chce sprawdzić przyznanie wakacji składkowych lub pobrać decyzję.
---

# Wakacje składkowe ZUS – status i pobranie odpowiedzi

Skill prowadzi przez portal eZUS (dawniej PUE ZUS) w przeglądarce użytkownika:
odczytuje status złożonych wniosków RWS i pobiera pliki z odpowiedzi ZUS.
Flow przeklikany na żywo w listopadzie 2026 r.

## Zasady bezpieczeństwa (obowiązkowe)

- **Logowanie robi użytkownik.** Nie wpisuj loginu, hasła, nie obsługuj
  login.gov.pl / Profilu Zaufanego / bankowości / kodu QR. Otwórz stronę
  logowania i poproś użytkownika o zalogowanie się.
- **Pobieranie plików** – przed pierwszym pobraniem zapytaj użytkownika,
  które pliki pobrać (nazwa, rozmiar). Jedna zgoda obejmuje pliki, które wymienił.
- Nie klikaj „Doślij załącznik”, „Nowa sprawa” ani niczego, co wysyła dokumenty.
- Na banerze cookies wybierz **„Odrzuć opcjonalne”**, chyba że użytkownik woli inaczej.
- **Prywatność: w eZUS zero zrzutów ekranu.** Obowiązuje sekcja niżej – bez wyjątków.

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
- **PESEL nie jest potrzebny.** Nie pytaj o PESEL ani numer dowodu i nie
  przyjmuj ich w czacie.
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
i zwracaj tylko potrzebne kawałki. Nie dołączaj do wyniku `location.search`
ani `location.href` (adres z `?category=…` wywołuje blokadę nawet w JSON) –
zwracaj samo `location.pathname`.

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
- **Wiersze tabeli:** używaj `table tbody tr` i wybieraj wiersz po treści
  (kolumna Okres, data odpowiedzi), nigdy po indeksie; pierwszy `tr` to
  nagłówek z tekstem „Zaznacz wszystkie…”.
- **Listy i menu:** kategorie w „Zobacz więcej (N)” to `li[role=option]`;
  pozycje menu ⋮ przy wierszu to `li` (klasa `eds-action-list-item`) –
  `byText('Zobacz szczegóły', 'li')`. Drugi klik ⋮ zamyka menu, więc przed
  kliknięciem sprawdź, czy menu nie jest już otwarte.
- **Radio i checkboxy** – klikaj ich etykiety. **Combobox** – kliknij element
  `[role=combobox]`, w następnym wywołaniu kliknij opcję `byText('2007')`.
- **Komunikaty walidacji:** odczytaj widoczne `mat-error, [role=alert],
  .error` przez `san()`.

## Ważna pułapka techniczna

eZUS to aplikacja SPA. **Po zalogowaniu nie wpisuj adresów URL ręcznie ani nie
przeładowuj strony** – pełne przejście pod adres (nawet poprawny) potrafi
wylogować sesję. Poruszaj się wyłącznie klikając elementy w aplikacji.
Większość linków w menu nie ma atrybutu `href` – szukaj ich skryptem po
tekście/roli (`byText`), nie po URL.

Adresy poniżej służą tylko do potwierdzenia, że jesteś we właściwym miejscu.

## Flow

### 1. Logowanie
- Jeśli karta użytkownika jest już w eZUS po zalogowaniu (np. `/ezus/...`),
  **nie otwieraj strony logowania** – wyjście z eZUS potrafi wylogować.
  Zainstaluj `window.wz` i przejdź do kroku 2. Jeśli karta jest już na
  `/ezus/logowanie` (strona logowania eZUS), też nic nie otwieraj: zainstaluj
  `window.wz` i poproś użytkownika o zalogowanie.
- Otwórz `https://www.zus.pl/portal/logowanie.npi` (to jedyne bezpośrednie
  wejście) i zainstaluj funkcje pomocnicze (`window.wz`).
- Baner cookies → „Odrzuć opcjonalne” (skryptem).
- Poproś użytkownika o zalogowanie się i poczekaj na potwierdzenie. Po
  logowaniu strona przeładowuje się w całości – zainstaluj `window.wz` ponownie.

### 2. Wybór konta
- Ekran „Wybierz konto w ZUS” (`/ezus/wybor-kontekstu`) → kliknij kafel
  **Konto płatnika** (pod nim imię, nazwisko i NIP). Kafel znajdziesz tak:
  `[...document.querySelectorAll('[role=link]')].find(e => e.innerText.trim().startsWith('Konto płatnika'))`.
  Kafle nie leżą w `main`, a `byText` ich nie znajdzie (tekst kafla to nazwa
  + dane pod nią). Nie listuj wszystkich kafli – „Konto indywidualne” pokazuje PESEL.
- Trafiasz na stronę główną płatnika (`/ezus/obszar-platnika/platnik/dashboard`).

### 3. Lista spraw RWS
- W lewym, ikonowym menu kliknij **Sprawy płatnika** (przycisk z etykietą
  „Sprawy płatnika”).
- Zakładka **Według tematyki** → pasek kategorii → rozwiń combobox
  **„Zobacz więcej (N)”** → na dole listy wybierz **Wakacje składkowe**.
  (Jeśli użytkownik już tam był, „Wakacje składkowe” może być od razu
  pierwszą kategorią na pasku.)
- Adres: `/ezus/obszar-platnika/sprawy?category=WAKACJE_SKLADKOWE`.
- **Nie klikaj** „Wakacje składkowe” na stronie głównej płatnika – ten link
  prowadzi do katalogu usług (składanie nowego wniosku), a nie do listy spraw.

### 4. Odczyt statusu
Tabela „Zwolnienie z obowiązku opłacania składek za wskazany miesiąc – RWS”
ma kolumny: Nazwa sprawy, **Etap sprawy**, Data rozpatrzenia, Data złożenia,
**Okres** (MM.RRRR), Termin na uzupełnienie, Akcje (⋮).

Odczytaj wszystkie wiersze skryptem (`innerText` komórek `table tr` przez
`san()`) i przedstaw użytkownikowi tabelkę. Interpretacja:
- „Zwolnienie przyznane” – wakacje przyznane za podany okres.
- Wypełniona kolumna „Termin na uzupełnienie” – ZUS wezwał do uzupełnienia;
  zgłoś to wyraźnie z terminem.
- Inne etapy raportuj dosłownie, nie zgaduj ich znaczenia.

Jeśli użytkownik pytał tylko o status – tu możesz skończyć.

### 5. Szczegóły sprawy
- W wierszu właściwego okresu kliknij **⋮** (combobox „Przycisk akcji wiersza
  numer N…”) → **Zobacz szczegóły**. (Druga opcja: „Doślij załącznik” – nie klikaj.)
- Strona `/ezus/obszar-platnika/sprawy/szczegoly-RWS/<id>` pokazuje m.in.:
  Data złożenia, Okres, „Zwolnienie wykorzystane za RRRR r.”, Data rozpatrzenia,
  „Bazowy kod tytułu prowadzenia działalności” (np. 0510), kod tytułu do rozliczenia składek
  finansowanych z budżetu państwa (np. 0514), stopę wypadkowej, podstawy wymiaru
  i kwoty składek finansowanych przez budżet państwa (emerytalna, rentowa,
  chorobowa, wypadkowa, FP+FS). Te dane przydają się księgowo (kod 0514/0594/0574
  na RCA) – zaproponuj ich wypisanie.
  Czytaj tylko skryptem przez `san()`, tylko blok z tymi danymi: wycinek
  zaczynaj od „Zwolnienie wykorzystane” albo „Data rozpatrzenia” i **kończ
  przed** „Odpowiedzi z ZUS” – dalej jest podgląd wniosku z danymi osobowymi.
  W środku bloku jest „Szczegóły sprawy” z imieniem i nazwiskiem („Kogo
  dotyczy”, „Kto wysłał do ZUS”) – wytnij ten fragment (od „Szczegóły sprawy”
  do „Podstawa Wymiaru”). „Fundusz Pracy i Fundusz Solidarnościowy” to jedna
  łączna kwota (FP+FS).
  Wynik narzędzia ucina się (`[TRUNCATED]`) już przy ok. 1000–2500 znakach,
  więc blok czytaj w dwóch–trzech wywołaniach (`s.slice(0, 900)`,
  `s.slice(900, 1800)`, …), aż dojdziesz do ostatniej kwoty (FP+FS). Kody tytułu
  mogą nie być w bloku z kwotami – poszukaj na tej stronie samych fraz
  „kod tytułu” skryptem zwracającym tylko dopasowanie
  (`/kod[^\n]{0,80}?tytułu[^\n]{0,80}?\b\d{4}\b/gi`). Nie znalazłeś → napisz,
  że kody są w `Informacja_rws-r-dane.pdf`; nie zgaduj ich.
- Niżej jest podgląd złożonego wniosku (z danymi osobowymi – nie czytaj go)
  i sekcja **Odpowiedzi z ZUS**.

### 6. Odpowiedź z ZUS
- Sekcja „Odpowiedzi z ZUS” – tabela: Typ dokumentu, Data otrzymania,
  Data odebrania, Kto odebrał, ⋮. Może być kilka odpowiedzi – najnowsza jest na górze.
- ⋮ przy odpowiedzi daje: **Zobacz szczegóły**, Pobierz PDF, Pobierz XML.
- Kliknij **Zobacz szczegóły** (`/ezus/obszar-platnika/sprawy/szczegoly/<id>`).
  Odpowiedź z decyzją to ta, której blok „Podsumowanie” zawiera
  `Informacja_rws-inf-zwol.pdf`. Przy kilku odpowiedziach zacznij od najnowszej;
  jeśli nie ma w niej tego pliku, sprawdź kolejną. Nie zakładaj tego w ciemno. Wiersz odpowiedzi wybieraj po dacie
  otrzymania, nie po indeksie. Listę plików sprawdzaj skryptem z kroku 7
  (tylko przyciski, nie tekst strony).
  Uwaga: otwarcie może zarejestrować odbiór pisma (Data odebrania). Kolumna
  „Data odebrania” na liście może pokazywać „-” mimo że odbiór już nastąpił.

### 7. Pobranie plików
W bloku **Podsumowanie** są przyciski plików. Listę plików (także
do sprawdzenia w kroku 6, czy to odpowiedź z decyzją) bierz **tylko z przycisków**,
nie z tekstu strony – zaraz pod listą zaczyna się podgląd pism:
`[...document.querySelectorAll('[role=button]')].filter(vis).map(e => san(e.innerText.trim())).filter(t => /\.(pdf|xml|zip)\b|\bUPO\b|^Pobierz wszystkie/i.test(t))`
(przyciski plików to `[role=button]`, samo `button, a` ich nie znajdzie; przycisk
pojedynczego pliku ma tekst „nazwa pliku + rozmiar”, np. „Informacja_rws-inf-zwol.pdf
69.847 KB”, **bez** słowa „Pobierz” – szukaj po nazwie pliku):
- `Urzędowe poświadczenie odbioru UPO (XML)`
- `Informacja_rws-inf-zwol.pdf` – informacja o zwolnieniu
- `Informacja_rws-r-dane.pdf` – **dane rozliczeniowe**; to ten plik biura
  rachunkowe/ifirma proszą o wgranie
- `Zaświadczenie_rws-r-zasw.pdf` – zaświadczenie o pomocy de minimis
- `Pobierz wszystkie pliki` – ZIP o nazwie `ODP DD-MM-RRRR GG-MM-SS.zip`

Pod listą plików jest **„Podgląd dokumentu”** z pismami ZUS. Pisma zawierają
PESEL i adres – **nie oglądaj podglądu i nie czytaj całego jego tekstu.**
Kwota pomocy jest w zaświadczeniu de minimis na stronie 2, sekcja **D**:
„…o wartości brutto X zł, stanowiącej równowartość Y euro…”. Jeśli jest
potrzebna, użyj skryptu, który zwraca **tylko** dopasowanie tego zdania:
`(document.body.innerText.match(/o wartości brutto ([\d\s\u00a0.,]+) zł,\s*stanowiącej równowartość ([\d\s\u00a0.,]+) euro/) || []).slice(1)`
(podgląd bywa w ramce – wtedy szukaj w `iframe.contentDocument`, jeśli jest
dostępny). Pusty wynik → poproś użytkownika, żeby przepisał kwotę z PDF
(kwota nie jest daną wrażliwą).

Zapytaj, co pobrać (domyślnie proponuj ZIP + osobno `Informacja_rws-r-dane.pdf`),
kliknij wybrane przyciski – **po jednym pliku na wywołanie**, każdy przez
`clickLater(el)` jako ostatnią rzecz w skrypcie, gdzie
`el = [...document.querySelectorAll('[role=button]')].filter(vis).find(e => e.innerText.includes('Informacja_rws-r-dane.pdf'))`
(dla ZIP-a: `.find(e => e.innerText.trim().startsWith('Pobierz wszystkie'))`) –
i poproś użytkownika o sprawdzenie folderu Pobrane –
z poziomu strony nie widać potwierdzenia pobrania. Data w nazwie ZIP-a
(`ODP DD-MM-RRRR …`) nie musi odpowiadać dacie odpowiedzi – to nie błąd. W raporcie pisz „kliknąłem
pobieranie, sprawdź folder Pobrane”, a nie „pobrałem”.

## Raport końcowy
Podaj: okres, etap sprawy, datę złożenia i rozpatrzenia, kody tytułu
ubezpieczenia, kwoty składek finansowanych z budżetu państwa i listę
pobranych plików. Jeśli wakacje są przyznane, przypomnij, że za ten miesiąc
składa się DRA + dwie RCA (z kodem wakacji, np. 0514, i z kodem bazowym).
Nie pisz ogólnie „jeśli termin minął” – policz: DRA za okres MM.RRRR składa
się do 20. dnia następnego miesiąca; gdy 20. wypada w sobotę, niedzielę albo
święto, termin przesuwa się na najbliższy dzień roboczy. Data rozpatrzenia
przed tym terminem →
zwykłe DRA z wakacjami, bez korekty. Po terminie → jeśli DRA za ten miesiąc
zostało już złożone z pełnymi składkami, potrzebna korekta.
Jeśli w „Odpowiedziach z ZUS” jest kilka pozycji, podaj, w której była decyzja
(patrz krok 6); pozostałe tylko z datą.
