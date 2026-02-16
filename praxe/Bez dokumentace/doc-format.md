# Doc Format – Šablona dokumentu

Každý vygenerovaný `.md` soubor musí dodržovat tento formát.
Konzistentní formát umožňuje automatické zpracování při generování uživatelské dokumentace.

---

## Frontmatter (povinný)

Každý soubor začíná YAML frontmatter blokem:

```yaml
---
title: "Název modulu nebo oblasti"
area: "název-hlavní-oblasti"           # např. autentizace, platby, uzivatele
module: "název-modulu"                 # název konkrétního modulu (vynech pro overview.md)
type: overview | module | index | glossary
source_files:
  - "src/auth/login.ts"
  - "src/auth/session.ts"
commit: "abc1234"                      # hash commitu, ze kterého byla extrakce provedena
extracted_at: "2025-01-15"
confidence: high | medium | low        # jak jistý jsi obsahem
needs_review: false                    # true pokud obsahuje TODO sekce
---
```

### Pole frontmatter – vysvětlení:

| Pole | Povinné | Popis |
|------|---------|-------|
| `title` | ✅ | Lidsky čitelný název |
| `area` | ✅ | Hlavní doménová oblast (slug) |
| `module` | Pro module type | Název modulu (slug) |
| `type` | ✅ | Typ dokumentu |
| `source_files` | ✅ | Soubory, ze kterých byl dokument extrahován |
| `commit` | ✅ | Git hash pro sledování aktuálnosti |
| `extracted_at` | ✅ | Datum extrakce |
| `confidence` | ✅ | Úroveň jistoty obsahu |
| `needs_review` | ✅ | Zda dokument obsahuje nejisté sekce |

---

## Šablona pro `overview.md` (přehled oblasti)

```markdown
---
[frontmatter s type: overview]
---

# [Název oblasti]

Stručný popis, co tato oblast systému dělá a proč existuje. 2–3 věty.

## Co tato oblast zahrnuje

Přehled hlavních odpovědností a funkcí. Piš v odstavcích, ne v bulletech.

## Hlavní koncepty

Vysvětli 2–5 klíčových konceptů, které jsou pro pochopení této oblasti nezbytné.
Každý koncept v samostatném odstavci s tučným názvem.

**[Název konceptu]**: Vysvětlení konceptu a jeho role v systému.

## Vztahy s ostatními oblastmi

Jak tato oblast interaguje s jinými částmi systému. Co potřebuje od ostatních
a co ostatním poskytuje.

## Dokumenty v této oblasti

- [Název modulu A](./modul-a.md) – Stručný popis
- [Název modulu B](./modul-b.md) – Stručný popis

<!-- TODO: vyžaduje ruční ověření --> použij pokud je sekce nejistá
```

---

## Šablona pro modulový dokument

```markdown
---
[frontmatter s type: module]
---

# [Název modulu]

Jeden odstavec popisující hlavní odpovědnost tohoto modulu. Co dělá a proč.

## Záměr a kontext

Proč tento modul existuje. Jaký problém řeší. V jakém kontextu se používá.
Kdy se volá / spouští.

## Co modul dělá

Detailní popis funkcionality. Piš z pohledu "co se stane, když..." ne "kód dělá...".

Pokud modul má více oddělených funkcí, použij podsekce:

### [Název funkce/procesu]

Popis konkrétní funkce.

## Vstupy a výstupy

**Vstupy**: Co modul přijímá (parametry, data z DB, eventy, HTTP requesty...).
Popiš každý vstup a jeho formát/typ.

**Výstupy**: Co modul vrací nebo produkuje (data, side effects, eventy...).

## Datové struktury

Pokud modul pracuje s důležitými datovými strukturami, popiš je zde.
Uveď klíčové atributy a jejich význam.

Příklad (pouze pokud pomáhá pochopení):
```
Uživatel:
  - id: unikátní identifikátor
  - stav: [aktivní | neaktivní | pozastavený]
  - role: [admin | editor | čtenář]
```

## Business pravidla a validace

Pravidla, která modul vynucuje. Podmínky, limity, výjimky.
Příklady: "Uživatel může mít maximálně 3 aktivní session", "Email musí být unikátní"

## Chybové stavy

Co se stane, když něco selže. Jak modul reaguje na chyby.
Jaké chybové stavy modul rozlišuje a co znamenají.

## Závislosti

**Závisí na**: Co tento modul potřebuje od ostatních
- [Název modulu/služby](odkaz) – k čemu ho používá

**Ostatní závisí na něm**: Co ostatní moduly z tohoto používají
- [Název modulu](odkaz) – jak ho používá

## Poznámky a omezení

Známé limitace, technický dluh, záměrná rozhodnutí která nemusí být zřejmá.

<!-- TODO: vyžaduje ruční ověření -->
Pokud existují nejasné části, označ je tímto komentářem a popiš, co je nejasné.
```

---

## Šablona pro `_index.md`

```markdown
---
title: "Přehled technické dokumentace"
type: index
extracted_at: "YYYY-MM-DD"
commit: "abc1234"
---

# Technická dokumentace – [Název systému]

Stručný popis systému. Co dělá, pro koho, jaký problém řeší. 3–5 vět.

## Jak číst tuto dokumentaci

Doporučené pořadí čtení pro různé čtenáře:
- Nový vývojář: začni s [oblastí X], pak [oblastí Y]
- Pro pochopení konkrétní funkce: viz [oblast Z]

## Přehled oblastí

| Oblast | Popis | Dokumenty |
|--------|-------|-----------|
| [Oblast A](./oblast-a/overview.md) | Co oblast dělá | N doc. |
| [Oblast B](./oblast-b/overview.md) | Co oblast dělá | N doc. |

## Technologický stack

Stručný přehled technologií použitých v systému.

## Datum poslední aktualizace

Extrahováno z commitu `abc1234` dne YYYY-MM-DD.
```

---

## Šablona pro `_glossary.md`

```markdown
---
title: "Slovník pojmů"
type: glossary
extracted_at: "YYYY-MM-DD"
---

# Slovník pojmů

Pojmy seřazeny abecedně. Pojmy označené ❓ jsou nejisté a vyžadují ověření.

## A

**[Pojem]**: Definice v 1–2 větách. Kde se v systému vyskytuje a jak se používá.

## B

...

## Stavové hodnoty

Přehled stavů, které datové entity mohou nabývat:

| Entita | Stav | Popis |
|--------|------|-------|
| Uživatel | aktivní | ... |
| Uživatel | pozastavený | ... |
```

---

## Co NEPATŘÍ do dokumentace

- Zdrojový kód (max. krátká ilustrativní ukázka v backtick bloku)
- Implementační detaily bez dopadu na logiku (refaktoring, optimalizace)
- TODOs vývojářů (jen pokud ovlivňují funkci)
- Interní poznámky vývojářů bez kontextu
- Duplicitní informace z jiného dokumentu (raději odkaz)
