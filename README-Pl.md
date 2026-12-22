# Zapis Meta AI

[English](README.md) | **Polski**

Skrypt Tampermonkey dla [meta.ai](https://www.meta.ai/), który przechwytuje na żywo Twoje pytania i odpowiedzi AI, pokazuje je w pływającym panelu podglądu i eksportuje do TXT, Markdown, HTML, PNG, PDF lub JSON.

Obsługuje więcej niż sam tekst: załączniki, obrazy i wideo generowane przez AI, widżety pogody, finansów, miejsc i produktów, karuzele postów społecznościowych, mapy, wykresy SVG/Canvas, tabele, listy zadań, bloki kodu i wzory LaTeX.

> To nieoficjalne narzędzie, niezwiązane z firmą Meta.

## Funkcje

- **Przechwytywanie na żywo** pytań (tekst, zdjęcia, wideo, załączniki plików) i odpowiedzi, także tych, które później znikają z czatu (oznaczone 🛡 jako „uratowane").
- **Pływający panel**, który można przeciągać, zmieniać jego rozmiar i minimalizować. Pozycja, rozmiar i ustawienia widoku są zapamiętywane.
- **Bogate renderowanie**: Markdown, nagłówki, zagnieżdżone listy, checkboxy zadań, tabele, bloki kodu, zwijane szczegóły oraz wzory LaTeX renderowane przez KaTeX, z zawijaniem długich równań.
- **Widżety odtwarzane w panelu**: prognoza pogody, karta finansowa z wykresem, miejsca z mapą, siatki produktów, karuzele postów społecznościowych i karty plików. Zrzuty map i wykresów (Canvas/SVG) są przechwytywane jako obrazy.
- **Miniatury mediów** załączników użytkownika oraz obrazów i wideo generowanych przez AI, osadzane także w eksportach PNG/PDF.
- **Deduplikacja i scalanie** powtarzających się skanów, dzięki czemu przewijanie zwirtualizowanej listy czatu nie dubluje ani nie gubi wpisów i ikonek.
- **Automatyczny język interfejsu**: polski lub angielski, wykrywany z języka interfejsu Meta AI, z językiem przeglądarki jako zapasem. Zmiana języka Meta AI przełącza panel na żywo.
- **Tryb debug** (🐞) z kopiowalnym raportem JSON i diagnozą DOM, przydatny przy zgłaszaniu problemów z przechwytywaniem.

## Instalacja

1. Zainstaluj [Tampermonkey](https://www.tampermonkey.net/) dla swojej przeglądarki.
2. Otwórz plik skryptu z tego repozytorium i kliknij **Raw**. Tampermonkey powinien zaproponować instalację.
   - Jeśli tak się nie stanie, otwórz panel Tampermonkey, utwórz nowy skrypt, wklej zawartość pliku i zapisz.
3. Otwórz [meta.ai](https://www.meta.ai/). W prawym dolnym rogu pojawi się przycisk **⋮⋮ Zapis AI (0)**. Liczba oznacza liczbę przechwyconych wpisów.

### Używane uprawnienia

| Deklaracja | Po co |
| --- | --- |
| `@match https://www.meta.ai/*` | Skrypt działa tylko na Meta AI. |
| `@run-at document-start` | Hooki muszą być zainstalowane, zanim strona utworzy wywołania sieciowe i canvas mapy. |
| `@require` KaTeX (jsDelivr) | Renderowanie wzorów LaTeX. |
| `unsafeWindow` | Przechwytywanie odpowiedzi Fetch/XHR strony (GraphQL/JSON) i hook canvasa mapy. |
| `GM_xmlhttpRequest` + `@connect` | Pobieranie miniatur mediów z ominięciem limitów CORS, aby osadzić je w eksportach. Hosty mediów są różne, stąd `@connect *`. |

## Użytkowanie

Kliknij przycisk **⋮⋮ Zapis AI**, aby otworzyć panel. Panel przeciągasz za nagłówek, sam przycisk też można przeciągnąć, a rozmiar panelu zmieniasz za jego róg.

| Element | Działanie |
| --- | --- |
| `<` `>` | Poprzedni / następny przechwycony wpis |
| `⟳` | Wczytaj historię z otwartego czatu (użyj po otwarciu istniejącej rozmowy) |
| `↕` | Rozwiń zwinięte wiersze kodu na stronie (np. „Ukryto 1 wiersz") i odśwież |
| `🗑` | Wyczyść bieżący czat z listy |
| `🐞` | Tryb debug: diagnostyka sieci i obrazków |
| **Całość: Wł/Wył** | Pokaż całą rozmowę sklejoną w jedną całość |
| **Pyt: Wł/Wył** | Pokaż lub ukryj dymki pytań |
| **Format: Wł/Wył** | Widok sformatowany albo surowy tekst źródłowy |
| Ikona zawijania | Zawijaj długie wiersze i długie równania |
| **Kopiuj** | Kopiuj tekst źródłowy (Markdown) |
| **Skocz do:** | Wybierz wpis z listy; **Usuń** kasuje tylko ten wpis |

Wskazówki:

- Po otwarciu starszej rozmowy najpierw ją przewiń, aby Meta AI wczytało wiadomości, a potem kliknij `⟳`.
- Jeśli odpowiedź zawiera zwinięty kod, kliknij `↕` przed wczytaniem, aby nie brakowało wierszy.
- Panel ma własne pionowy i poziomy pasek przewijania; poziomy pomaga przy szerokich tabelach i surowym tekście.

## Eksporty

Eksport obejmuje wybrany wpis albo całą rozmowę, gdy **Całość** jest włączona.

| Przycisk | Wynik |
| --- | --- |
| **TXT** | Zwykły tekst, widżety zamienione na tekst |
| **MD** | Źródłowy Markdown, widżety zamienione na tekst, media jako markery `[Obraz AI #N]` |
| **HTML** | Samodzielna strona WWW ze sformatowanym widokiem |
| **PNG** | Jeden długi obraz z osadzonymi miniaturkami |
| **PDF** | Wielostronicowy dokument A4 z osadzonymi miniaturkami |
| **DRUK** | Wektorowy wydruk przez okno drukowania przeglądarki (także „Zapisz jako PDF") |
| **JSON** | Oczyszczone przechwycone dane i historia, bez duplikatów |

W eksportach obrazowych i PDF wideo reprezentują miniaturki.

## Język

Nie ma ustawienia języka. Skrypt wykrywa go w tej kolejności:

1. Język strony (`<html lang>`), czyli język interfejsu Meta AI.
2. Języki przeglądarki (`navigator.languages`).
3. Angielski jako zapas.

Polski daje polski interfejs, każdy inny język przechodzi na angielski. Zmiana języka Meta AI przełącza panel, widżety i eksporty na żywo, bez przeładowania.

Tekst zapisywany w historii (markery mediów, np. `[Obraz AI #1]`, oraz generyczne placeholdery, np. `[Pliki]`) jest zapisywany w bieżącym języku i odczytywany w obu językach, więc czaty przechwycone przy polskim interfejsie poprawnie wyświetlą się i wyeksportują po angielsku i odwrotnie.

## Jak to działa

- Skrypt startuje przy `document-start` i podpina się pod strumień Fetch/XHR strony, aby przechwytywać ładunki GraphQL/JSON, a dodatkowo skaner DOM serializuje widoczny czat (wiadomości, widżety, karty, media) do Markdown.
- Oba źródła są scalane i deduplikowane, co obejmuje też treść istniejącą tylko w DOM, np. zrzuty mapy. Canvas mapy ma hook `preserveDrawingBuffer`, aby zrzuty nie były puste.
- Przechwycona historia jest trzymana osobno dla każdego czatu w `sessionStorage` karty; pozycja i rozmiar panelu oraz przełączniki są trzymane w `localStorage`.

## Prywatność

- Wszystko działa lokalnie w Twojej przeglądarce. Nie ma serwera i nic nie jest wysyłane.
- Dostęp do sieci ogranicza się do pobrania KaTeX z CDN jsDelivr oraz miniatur mediów z CDN Meta, gdy eksport musi je osadzić.
- Historia czatu żyje w `sessionStorage`, więc zamknięcie karty ją kasuje. Wyeksportuj to, co chcesz zachować.
- Raport debug może zawierać fragmenty Twojej rozmowy. Przejrzyj go przed udostępnieniem w zgłoszeniu.

## Ograniczenia

- Struktura strony i ładunki Meta AI zmieniają się z czasem; przechwytywanie albo typ widżetu może przestać działać do czasu aktualizacji skryptu. Pomagają w diagnozie przeładowanie `⟳` i raport debug.
- Bardzo długie rozmowy z wieloma obrazami dają ciężkie eksporty PNG/PDF, bo miniaturki są osadzane jako Base64.
- Przechwycić można tylko treść wczytaną na stronie; starsze czaty przewiń przed wczytaniem przez `⟳`.

## Zgłaszanie problemów

Otwórz panel, włącz tryb debug (🐞), kliknij **Kopiuj raport debug (JSON)** i dołącz raport do zgłoszenia po usunięciu danych prywatnych. Raport zawiera wykryty język interfejsu (`language`, `languageSource`, `languageRaw`), podsumowanie przechwyconych wpisów, ostatni skan DOM i ostatnie pakiety sieciowe.
