# Flow – wakacje składkowe (RWS)

Graf obu skilli. Renderuje się na GitHubie (Mermaid).
Kolory: niebieski – skill robi sam, żółty – pyta użytkownika, czerwony – stop.
Źródłem prawdy są pliki `SKILL.md` – graf to poglądowy skrót.

```mermaid
flowchart TD
  S([Start: skill wakacje-zus-wniosek]) --> ZG{Karta zgody przed eZUS: Rozumiem, działaj?}
  ZG -- Przerwij --> STOP0([STOP: nic w eZUS])
  ZG -- tak --> L[Logowanie eZUS – robi użytkownik, chyba że już zalogowany]
  L --> KP[Konto płatnika: NIP z kafla]
  KP --> M[Docelowy miesiąc = bieżący + 1, rok R]
  M --> RWS[Sprawy płatnika → Wakacje składkowe: lista spraw RWS]
  RWS --> Q1{Sprawa z okresem w roku R przyznana lub w toku?}
  Q1 -- tak --> STOP1([STOP: zwolnienie w roku R już wykorzystane])
  Q1 -- nie --> QR{Sprawa w roku R odrzucona lub wycofana?}
  QR -- tak --> ASKR[/Zgłoś i zapytaj, czy kontynuować/] --> DR
  QR -- nie --> DR{Szkic RWS w Robocze?}
  DR -- tak --> INFDR[Info: pomijam szkic, nowy wniosek]
  DR -- nie --> CEIDG
  INFDR --> CEIDG[CEIDG po NIP: PKD, status, spółki cywilne]
  CEIDG --> Q2{Działalność aktywna?}
  Q2 -- nie --> STOP2([STOP: trzeba być płatnikiem składek])
  Q2 -- tak --> GUS[GUS: klucze 2007 → 2025, gdy CEIDG ma PKD 2007]
  GUS --> Q3{Kod 2025 potrzebny we wniosku i przejście 1 na wiele?}
  Q3 -- nie --> PKDOK[Kod PKD ustalony: do 31.12.2026 kod 2007 bez przeliczania]
  Q3 -- tak --> ASKPKD[/Która podklasa PKD 2025?/]
  ASKPKD --> PKDOK
  PKDOK --> SUDOP[SUDOP po NIP, 3 lata: pomoc de minimis, EUR, wielkość]
  SUDOP --> PROP[Propozycje odpowiedzi ze źródłami]
  PROP --> Q4{Wcześniej przyznane RWS?}

  Q4 -- tak: ścieżka A --> REF[Wzór: ostatni przyznany wniosek]
  REF --> ZAS[Zaświadczenia de minimis ze spraw z 3 lat]
  ZAS --> DMA[De minimis wg SUDOP: pomoc z 3 lat = korzystałem]
  DMA --> ASKA[/Jedno pytanie: czy coś się zmieniło? inna pomoc? warunki wakacji spełnione?/]

  Q4 -- nie: ścieżka B --> Q5{SUDOP pokazuje pomoc?}
  Q5 -- tak --> DMB1[De minimis = korzystałem]
  Q5 -- nie --> DMB2[De minimis do potwierdzenia]
  DMB1 --> ASKB
  DMB2 --> ASKB[/Propozycje do potwierdzenia z wyjaśnieniami: wielkość, powiązania, przekształcenia, ryby i rolnictwo, de minimis, warunki wakacji/]

  ASKA --> QA{Odpowiedź użytkownika}
  QA -- tak samo --> Q6{Zaświadczenia czy oświadczenie?}
  QA -- zmieniło się X --> ASKCH[/Dopytaj tylko o zmiany/] --> Q6
  QA -- od nowa --> ASKB
  ASKB --> Q6
  Q6 -- zaświadczenia --> ATT[Pobranie zaświadczeń, w kroku 9 wgrywa użytkownik]
  Q6 -- oświadczenie --> SUM[Kwota EUR = suma z SUDOP]
  Q6 -- nie korzystałem --> FILL
  ATT --> FILL[Katalog usług → RWS: kreator kroki 1–9 bez przerw]
  SUM --> FILL
  FILL --> Q7{Na ekranie coś spoza zebranych danych?}
  Q7 -- tak --> ASKX[/Dopytaj/] --> FILL
  Q7 -- nie --> SUMM[Krok 10: podsumowanie czytane w całości i porównane]
  SUMM --> USIGN[/Użytkownik: Podpisz i wyślij + metoda podpisu/]
  USIGN --> Q8{Wysłane?}
  Q8 -- nie --> CANCEL[Szkic zostaje lub usunięcie za zgodą]
  Q8 -- tak --> SEND[Weryfikacja w Wysłane, 30 dni na decyzję]
  SEND --> FIN
  CANCEL --> FIN
  FIN[Na koniec: PKD 2007 w CEIDG? → zalecenie aktualizacji do PKD 2025] --> E([Koniec])

  P([Start: skill wakacje-zus-pobierz]) --> PZG{Karta zgody przed eZUS: Rozumiem, działaj?}
  PZG -- Przerwij --> PSTOP([STOP: nic w eZUS])
  PZG -- tak --> PL[Logowanie + Konto płatnika]
  PL --> PR[Lista spraw RWS: etap, okres, terminy]
  PR --> PQ{Tylko status?}
  PQ -- tak --> PE([Raport statusu])
  PQ -- nie --> PD[Szczegóły sprawy: kody tytułu, kwoty → odpowiedź z decyzją]
  PD --> PF[/Które pliki pobrać?/]
  PF --> PG[Pobranie: Informacja_rws-r-dane.pdf, zaświadczenie, ZIP]
  PG --> PE2([Raport: kody 0510/0514, kwoty, pliki, termin DRA])

  classDef auto fill:#E6F1FB,stroke:#185FA5,color:#0C447C
  classDef ask fill:#FAEEDA,stroke:#854F0B,color:#633806
  classDef stop fill:#FCEBEB,stroke:#A32D2D,color:#791F1F
  class KP,M,RWS,INFDR,PROP,CEIDG,GUS,PKDOK,SUDOP,REF,ZAS,DMA,DMB1,DMB2,ATT,SUM,FILL,SUMM,SEND,CANCEL,FIN,PL,PR,PD,PG auto
  class ASKPKD,ASKA,ASKB,ASKX,ASKCH,USIGN,PF,L,ZG,PZG,ASKR ask
  class STOP0,STOP1,STOP2,PSTOP stop
```

## Źródła danych, które skill odczytuje sam

| Dane | Źródło | Sprawdzone |
|---|---|---|
| Lista spraw RWS, statusy, okresy | eZUS → Sprawy płatnika → Wakacje składkowe | tak |
| Odpowiedzi z poprzedniego wniosku | eZUS → szczegóły sprawy → podgląd wniosku (skryptem, bez danych płatnika) | tak |
| Kwota de minimis z RWS (zł i EUR) | eZUS → odpowiedź → zaświadczenie, sekcja D (skryptem tylko to zdanie); domyślnie SUDOP | tak |
| NIP | eZUS → kafel „Konto płatnika” (strony „Dane płatnika” skill nie otwiera) | tak |
| Kody tytułu, kwoty składek z budżetu państwa | eZUS → szczegóły sprawy RWS | tak |
| Przeważające PKD i wersja, status firmy | CEIDG – publiczna wyszukiwarka po NIP | tak |
| Przejście PKD 2007 → 2025 | GUS klasyfikacje.stat.gov.pl → PKD 2007 → Klucze przejścia 2007->2025 | tak |
| Cała pomoc de minimis z 3 lat (EUR, organ, PKD, wielkość) | UOKiK SUDOP – wyszukiwanie po NIP (CSV) | tak |
| Krok 11 „Podpis i wysyłka” | robi użytkownik (4 metody podpisu wg poradnika ifirma) | nie klikane |
