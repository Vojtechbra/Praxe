# Impact Mapping – Mapování změn kódu na dokumenty

Tento dokument popisuje, jak přeložit seznam změněných kódových souborů
na seznam dokumentů, které je potřeba aktualizovat.

---

## Primární mapování – přes frontmatter

Nejspolehlivější způsob: každý `.md` soubor má ve frontmatter pole `source_files`.

```yaml
---
source_files:
  - "src/auth/session.ts"
  - "src/auth/token.ts"
---
```

### Postup:
1. Získej seznam změněných souborů z diffu
2. Pro každý změněný soubor prohledej frontmatter všech `.md` dokumentů
3. Dokument, jehož `source_files` obsahuje změněný soubor, je dotčen

### Pokud `source_files` chybí:
Dokumentace nemusí mít vyplněný frontmatter. V takovém případě použij
sekundární mapování níže.

---

## Sekundární mapování – podle adresářové struktury

Předpoklad: adresářová struktura dokumentace zrcadlí oblasti kódu.

```
src/auth/          →  docs/logic/auth/
src/payments/      →  docs/logic/payments/
src/notifications/ →  docs/logic/notifications/
src/users/         →  docs/logic/uzivatele/  (pozor na překlady!)
```

### Postup:
1. Vezmi cestu změněného souboru: `src/auth/session.ts`
2. Extrahuj oblast: `auth`
3. Najdi odpovídající adresář v dokumentaci: `docs/logic/auth/`
4. Projdi dokumenty v tomto adresáři a hledej ten, který popisuje `session`

### Kdy toto mapování selže:
- Dokumentace má jiné členění než kód (feature-based vs. layer-based)
- Oblast má jiný název v dokumentaci než v kódu
- Jeden dokumentační soubor pokrývá více kódových adresářů

---

## Terciární mapování – fulltext hledání

Poslední záchrana: hledej název třídy, funkce nebo modulu napříč dokumentací.

```bash
grep -r "SessionManager\|validateSession\|SESSION_TTL" docs/logic/
```

Pokud najdeš výskyt → tento dokument je pravděpodobně dotčen.

---

## Rozhodovací strom: má změna dopad na dokumentaci?

```
Je změněný soubor testovací? (*.test.*, *.spec.*, __tests__/)
│
├── ANO → [SKIP] – testy nedokumentujeme
│
└── NE → Je to konfigurační / dependency soubor?
          (package.json, *.lock, *.env, docker-compose.yml)
          │
          ├── ANO → Mění konfig byznysové chování? (timeouty, limity, feature flagy)
          │         ├── ANO → Dotčeno, hledej relevantní dokument
          │         └── NE → [SKIP]
          │
          └── NE → Je to styling / markup?
                   (*.css, *.scss, *.html bez logiky, *.svg)
                   │
                   ├── ANO → [SKIP]
                   │
                   └── NE → Je to interní utility bez byznysové logiky?
                             (helper funkce, formátovací funkce, pure transformace)
                             │
                             ├── ANO → [SKIP]
                             │
                             └── NE → DOTČENO – najdi odpovídající dokument
```

---

## Speciální případy mapování

### Sdílené utility s širokým dopadem

Pokud se změnil soubor, který používá mnoho modulů (např. `src/utils/auth-helpers.ts`),
mapuj na **všechny dokumenty**, které popisují oblasti využívající tyto utility.

Jak zjistit, kdo utility používá:
```bash
grep -r "auth-helpers\|authHelpers" src/ --include="*.ts" -l
```

Pak mapuj každý z nalezených souborů na dokumenty dle primárního mapování.

### Databázové migrace

Migrace patří vždy k dokumentaci datové struktury příslušné entity.

```
migrations/1234567_add_last_active_users.ts → docs/logic/uzivatele/user-model.md
```

Hledej název entity v názvu migračního souboru.

### Sdílené typy a interfaces

```
src/types/user.ts → všechny dokumenty které popisují User entitu
src/types/api-response.ts → docs/logic/api/overview.md (pokud existuje)
```

### Nové soubory (jen `+` v diffu, žádné `-`)

Nový kódový soubor = potenciálně nový dokumentační soubor.
Ale jen pokud obsahuje byznysovou logiku, ne jen typy nebo utility.

Postup:
1. Zjisti oblast nového souboru (z cesty)
2. Zkontroluj zda oblast má `overview.md`
3. Pokud ano: přidej sekci do `overview.md` nebo vytvoř nový modulový dokument
4. Pokud ne: vytvoř `overview.md` i modulový dokument

### Přejmenované / přesunuté soubory

```diff
diff --git a/src/auth/login.ts b/src/auth/authentication.ts
similarity index 92%
rename from src/auth/login.ts
rename to src/auth/authentication.ts
```

Toto je přejmenování. Dopad na dokumentaci:
1. Aktualizuj `source_files` ve frontmatter dokumentu
2. Pokud název souboru je v dokumentaci zmiňován, aktualizuj ho
3. Pokud se změnilo i chování (92% podobnost → 8% se změnilo), zpracuj i diff

---

## Výstup impact mappingu

Po dokončení mappingu sestav tabulku:

```
IMPACT MAPA:

DOTČENÉ DOKUMENTY:
┌─────────────────────────────┬──────────────────────┬──────────────┐
│ Dokument                    │ Kódový soubor         │ Typ dopadu   │
├─────────────────────────────┼──────────────────────┼──────────────┤
│ auth/session.md             │ src/auth/session.ts   │ update       │
│ auth/session.md             │ src/config/auth.ts    │ update       │
│ notifications/email.md [NEW]│ src/notifications/... │ add          │
└─────────────────────────────┴──────────────────────┴──────────────┘

PŘESKOČENÉ SOUBORY:
• src/auth/session.test.ts – testovací soubor
• src/utils/date-format.ts – utility bez byznysové logiky
• package-lock.json – dependency lock soubor
```

Tuto tabulku zahrň do prezentace plánu pro uživatele (Krok 5).
