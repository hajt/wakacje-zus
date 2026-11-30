# wakacje-zus

Dwa skille dla Claude do obsługi **wakacji składkowych ZUS** (wniosek RWS)
na portalu eZUS – Claude klika w Twojej przeglądarce (np. Claude in Chrome),
a Ty tylko się logujesz, potwierdzasz odpowiedzi i podpisujesz.

| Skill | Do czego |
|---|---|
| `wakacje-zus-wniosek` | Złożenie wniosku RWS. Sam zbiera dane (poprzednie wnioski w eZUS, PKD z CEIDG, klucze PKD z GUS, pomoc de minimis z SUDOP), proponuje odpowiedzi do potwierdzenia, wypełnia kreator i zatrzymuje się na podsumowaniu – podpis i wysyłkę robisz Ty. |
| `wakacje-zus-pobierz` | Sprawdzenie statusu wniosków RWS i pobranie odpowiedzi ZUS (`Informacja_rws-r-dane.pdf`, informacja o zwolnieniu, zaświadczenie de minimis, ZIP) + kody do DRA/RCA. |

## Status

Przetestowane na żywo (listopad 2026, formularz RWS 3.0):
- pobieranie statusu i decyzji,
- składanie wniosku – ścieżka „składałem już wcześniej” (wzór z poprzedniego wniosku),
- odczyt danych z eZUS, CEIDG, GUS i SUDOP,
- tryb bez zrzutów ekranu w eZUS (patrz „Prywatność”).

Jeszcze nie przetestowane na prawdziwym koncie:
- ścieżka „składam pierwszy raz”,
- ekran podpisu po „Podpisz i wyślij” (skill i tak oddaje go użytkownikowi),
- wspólnicy spółek cywilnych, działalność rolna/rybacka (dodatkowe pytania).

Coś nie działa? Zgłoś [issue](../../issues/new/choose) – opisz krok i co się stało.
**Nie wklejaj PESEL-u, numeru dowodu ani zrzutów ekranu z danymi osobowymi.**

## Wymagania

- Claude z dostępem do przeglądarki (np. rozszerzenie Claude in Chrome).
- Konto w eZUS z dostępem do konta płatnika.

## Instalacja

Skopiuj katalogi z `skills/` do katalogu skilli Claude
(np. `~/.claude/skills/` w Claude Code) albo wgraj je jako skille w aplikacji Claude.

## Jak używać

Otwórz nową rozmowę w aplikacji Claude albo w Claude Code (z podłączonym
Claude in Chrome – nie w panelu bocznym, patrz „Prywatność”) i napisz np.:
- „Chcę złożyć wniosek o wakacje składkowe.”
- „Sprawdź status moich wakacji składkowych i pobierz decyzję.”

Wniosek składa się **w miesiącu poprzedzającym** miesiąc zwolnienia
(kreator sam ustawia „bieżący miesiąc + 1”), raz w roku kalendarzowym.

## Chcesz najpierw zobaczyć, jak to działa?

Normalny tryb też nigdy sam nie podpisuje ani nie wysyła wniosku – zawsze
kończy na podsumowaniu. Tryb testowy dodatkowo przechodzi cały flow nawet
wtedy, gdy w danym roku masz już wykorzystane wakacje, i na końcu proponuje
usunięcie szkicu. Przydaje się też do zgłaszania błędów.

> Chcę złożyć wniosek o wakacje składkowe. Tryb testowy – nie wysyłaj.

## Flow

Graf obu ścieżek i lista źródeł danych: [FLOW.md](FLOW.md).

## Jak to działa

- Logowanie do eZUS i podpis wniosku zawsze wykonuje użytkownik – skille nie
  obsługują haseł, Profilu Zaufanego ani podpisu.
- Odpowiedzi w oświadczeniach skill proponuje na podstawie rejestrów
  i poprzedniego wniosku, ale każdą musisz potwierdzić.
- ZUS zmienia interfejs – jeśli coś nie pasuje, zgłoś issue.

## Prywatność

Claude w przeglądarce zwykle „widzi” stronę przez zrzuty ekranu, a zrzuty
trafiają do rozmowy, czyli na serwery Anthropic. eZUS pokazuje PESEL, numer
dowodu, adres i telefon, więc w eZUS skille działają inaczej:

- nie robią zrzutów ekranu i nie używają narzędzi czytających całą stronę;
- czytają i klikają tylko skryptem na stronie, a skrypt maskuje PESEL, numer
  dowodu i telefon jeszcze w przeglądarce, zanim cokolwiek trafi do Claude'a;
- nie otwierają strony „Dane płatnika” i nie czytają kroku z danymi płatnika
  w kreatorze;
- nie pytają o PESEL ani numer dowodu (nie są potrzebne).

Strony publiczne (CEIDG, GUS, SUDOP) skill może oglądać normalnie.

Przed wejściem do eZUS skill pokazuje kartę zgody z tymi informacjami
i bez Twojego „Rozumiem, działaj” nie rusza dalej. Na stronach eZUS rozmywa
też pola z PESEL-em, numerem dowodu i telefonem, więc nawet przypadkowy zrzut
nie pokaże ich czytelnie.

Twoja część:
- uruchamiaj skill z Claude Code albo aplikacji Claude, a nie z panelu
  bocznego Chrome (panel boczny może sam robić zrzut aktywnej karty);
- jeśli chcesz kontrolować każdy krok, włącz w Claude in Chrome tryb
  „Manually approve” – zatwierdzasz wtedy każdą akcję i możesz odmówić
  każdej prośby o zrzut ekranu na zus.pl;
- jeśli nie chcesz, żeby rozmowa służyła do trenowania modeli, wyłącz to
  w ustawieniach prywatności Claude; po złożeniu wniosku możesz usunąć czat.

To zasady w instrukcji dla modelu, a nie blokada techniczna. Jeśli zobaczysz,
że Claude robi zrzut ekranu w eZUS, przerwij i zgłoś issue.

## Zastrzeżenie

To nie jest porada prawna ani podatkowa. Odpowiedzi w oświadczeniach wniosku
składa użytkownik pod rygorem odpowiedzialności karnej.

## Licencja

[MIT](LICENSE) – możesz swobodnie używać, forkować i modyfikować.
