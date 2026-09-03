# Skille Gaius-Lex API

## Api-Key
Aby otrzymać Api-Key, należy skontaktować się z zespołem Gaius-Lex pod adresem kontakt at gaius-lex.pl.

## Katalog skilli

Ten katalog to **gotowe opisy** poszczególnych obszarów [API Gaius-Lex](https://api.gaius-lex.pl): jakie są endpointy, parametry, autoryzacja i typowe sposoby użycia. Możesz z nich korzystać **samodzielnie** (czytasz pliki `SKILL.md`) albo **w Cursorze** — wtedy asystent ma kontekst przy pisaniu integracji.

**Formalna specyfikacja:** [Gaius-Lex API 2.0 (OpenAPI)](https://openapi.echoapi.com/swagger/v3/5f57a7697802000?locale=en)  
**Środowisko produkcyjne:** `https://api.gaius-lex.pl`

## Claude Code

__Preferowalna forma instalacji__   

Ten katalog to marketplace pluginów Claude Code. Instalacja:

```
/plugin marketplace add Gaius-Lex/api-skills
/plugin install gaius-lex-api@gaius-lex
```

Wszystkie skille trafią wtedy pod `skills/`. Przy instalacji Claude Code zapyta raz o **Api-Key** (przechowywany w Keychain) — używany potem przez wszystkie skille w nagłówku `Authorization: Api-Key ...`.

Jeśli prompt o klucz się nie pojawi (znany bug), ustaw go ręcznie:

```
/plugin → Gaius-Lex API → Configure options
```

albo

```
claude plugin install gaius-lex-api@gaius-lex --config api_key=YOUR_KEY
```

## Pozostałe rozwiązania agentowe 

**Alternatywnie**, bez pluginu, przez [`npx skills`](https://www.skills.sh/agent/):

```
npx skills add Gaius-Lex/api-skills --skill gaius-api-search
```

Skille leżą w top-level `skills/`, więc oba sposoby instalacji działają na tym samym repo bez duplikacji plików.

**Api-Key przy `npx skills`:** to narzędzie nie zna `userConfig` (żadnych promptów, flag typu `--env`, configu) — sam kopiuje pliki `SKILL.md`. Klucz trzeba ustawić przez zmienną środowiskową **przed** startem Claude:

```
export GAIUS_LEX_API_KEY=twoj_klucz
```

Skille odwołują się do niego jako `$GAIUS_LEX_API_KEY` w nagłówku `Authorization: Api-Key $GAIUS_LEX_API_KEY` — działa to niezależnie od instalatora (zwykła ekspansja zmiennej w shellu przy wywołaniu `curl`), więc to samo repo obsługuje zarówno plugin (`${user_config.api_key}` z promptu), jak i `npx skills` (ręczny `export`).

## Czego będziesz potrzebować

- **Klucz API organizacji** (w nagłówku `Authorization: Api-Key …` tam, gdzie skill to opisuje).
- Dostęp do dokumentacji wybranego obszaru — zacznij od indeksu poniżej.

## Jak zacząć

1. Otwórz **[indeks — `gaius-lex-api-catalog/SKILL.md`](skills/gaius-lex-api-catalog/SKILL.md)** — zobaczysz tabelę: który plik dotyczy którego typu funkcji (wyszukiwanie, pliki, agent, KRS itd.).
2. Wejdź w wybrany **`…/SKILL.md`** — tam są konkretne ścieżki HTTP, pola i uwagi (np. limity, BETA).
3. Dopasuj to do OpenAPI — skill ma skrócić orientację, Swagger ma pełne schematy.

**Przykłady na start:** wyszukiwanie i pobieranie treści po `gLexID` → [`gaius-api-search/SKILL.md`](skills/gaius-api-search/SKILL.md); wgrywanie i odczyt plików → [`gaius-api-files/SKILL.md`](skills/gaius-api-files/SKILL.md); KRS → [`gaius-api-krs/SKILL.md`](skills/gaius-api-krs/SKILL.md).

## Proste scenariusze

| Chcę… | Skill |
|--------|--------|
| Zadać **złożone pytanie prawne** z narzędziami i źródłami (asynchronicznie) | [`gaius-api-agent`](skills/gaius-api-agent/SKILL.md) |
| Znaleźć akt lub orzeczenie po tytule / sygnaturze, potem pobrać **pełny tekst** z bazy | [`gaius-api-search`](skills/gaius-api-search/SKILL.md) (`/search` → `gLexID` → `/document-glexid`) |
| **Wgrać plik** (PDF, TXT, DOCX…), potem **odczytać treść** lub znaleźć frazę we wgranych dokumentach | [`gaius-api-files`](skills/gaius-api-files/SKILL.md) |
| **Semantycznie zapytać** (`query-documents`) albo **wyszukać frazę w jednym pliku** (`document-search`); typowy flow **po** uploadzie API (`external/vectorize`, np. OCR `*.txt`) — opis w obu skillach | [`gaius-api-files`](skills/gaius-api-files/SKILL.md), [`gaius-api-query-documents`](skills/gaius-api-query-documents/SKILL.md) |
| Dostać **jedną odpowiedź** na pytanie (research, bez pełnego agenta) | [`gaius-api-answer`](skills/gaius-api-answer/SKILL.md) |
| Przetworzyć skan **OCR** (obraz/PDF → tekst) | [`gaius-api-ocr`](skills/gaius-api-ocr/SKILL.md) |
| Sprawdzić **KRS** (powiązania, zarząd, umowa spółki) | [`gaius-api-krs`](skills/gaius-api-krs/SKILL.md) |
| **Zanonimizować** tekst przed dalszym użyciem | [`gaius-api-anonymization`](skills/gaius-api-anonymization/SKILL.md) |
| Uruchomić **weryfikację dokumentu** (workflow z pollingiem) | [`gaius-api-doc-verification`](skills/gaius-api-doc-verification/SKILL.md) |
| Analiza **abusivity** / **tez** / **reguł** (funkcje BETA) | [`gaius-api-abusivity`](skills/gaius-api-abusivity/SKILL.md), [`gaius-api-theses`](skills/gaius-api-theses/SKILL.md), [`gaius-api-rule-analysis`](skills/gaius-api-rule-analysis/SKILL.md) |

## Cursor

Jeśli pracujesz w **Cursorze**, możesz podpiąć ten folder jako [skills](https://docs.cursor.com/context/skills) — wtedy w czacie łatwiej odwołać się do konkretnego API (np. „według gaius-api-search…”).

## Spis skilli

| Skill | Temat |
|-------|--------|
| [gaius-lex-api-catalog](skills/gaius-lex-api-catalog/SKILL.md) | Indeks wszystkich |
| [gaius-api-agent](skills/gaius-api-agent/SKILL.md) | Agent, profile, polling |
| [gaius-api-search](skills/gaius-api-search/SKILL.md) | Wyszukiwanie, źródła, dokument po `gLexID` |
| [gaius-api-files](skills/gaius-api-files/SKILL.md) | Pliki `external`, lista, treść po `fileId` |
| [gaius-api-query-documents](skills/gaius-api-query-documents/SKILL.md) | `query-documents`, `document-search` (Mój dysk / `external` + Api-Key) |
| [gaius-api-answer](skills/gaius-api-answer/SKILL.md) | Answer API |
| [gaius-api-ocr](skills/gaius-api-ocr/SKILL.md) | OCR |
| [gaius-api-anonymization](skills/gaius-api-anonymization/SKILL.md) | Anonimizacja |
| [gaius-api-doc-verification](skills/gaius-api-doc-verification/SKILL.md) | Weryfikacja dokumentów |
| [gaius-api-abusivity](skills/gaius-api-abusivity/SKILL.md) | Abusivity (BETA) |
| [gaius-api-theses](skills/gaius-api-theses/SKILL.md) | Tezy (BETA) |
| [gaius-api-rule-analysis](skills/gaius-api-rule-analysis/SKILL.md) | Analiza reguł (BETA) |
| [gaius-api-krs](skills/gaius-api-krs/SKILL.md) | KRS (BETA) |

Pełniejsza tabela po angielsku — w **[gaius-lex-api-catalog/SKILL.md](skills/gaius-lex-api-catalog/SKILL.md)**.

---

Sekcje **„Kod”** w niektórych skillach to tylko skrót do modułów backendu — **do integracji HTTP nie są potrzebne**; możesz je zignorować.
