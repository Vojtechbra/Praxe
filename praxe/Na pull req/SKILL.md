---
name: code-logic-diff
description: >
  Aktualizuje technickou dokumentaci na základě změn v pull requestu nebo git diffu.
  Analyzuje co se v kódu změnilo, identifikuje dotčené dokumenty a provede
  minimální cílené úpravy. Vhodný pro průběžnou údržbu dokumentace po každém PR.
---

# Code Logic Diff – Aktualizace dokumentace z PR / git diffu

Tento skill provede Claude Code procesem analýzy kódových změn a odpovídající
aktualizace existující dokumentace. Pracuje inkrementálně – mění jen to, co
změnil kód.

## Kdy použít tento skill

- Po merge každého PR, který obsahuje logické změny (ne jen styling, testy, deps)
- Při pravidelném "doc sync" spouštěném z CI/CD pipeline
- Když chceš dokumentovat konkrétní změnu bez přepsání celé dokumentace

Pro případ, kdy **žádnou dokumentaci nemáš**, použij skill `code-logic-extractor`.
Pro **kompletní přepsání** zastaralé dokumentace, použij skill `code-logic-rewrite`.

> 💡 Tento skill je navržen pro **inkrementální změny**. Pokud PR obsahuje
> rozsáhlý refaktoring (přejmenování oblastí, změna architektury), zvažuj
> `code-logic-rewrite` místo tohoto skillu.

---

## Vstup

Skill přijímá **jeden ze tří formátů** kódových změn:

### Možnost A – Git diff (text)
```
Použij skill code-logic-diff.
Diff:
[vložený výstup git diff nebo patch soubor]
Dokumentace: /home/user/projekt/docs/logic/
```

### Možnost B – Git commit hash nebo range
```
Použij skill code-logic-diff.
Repozitář: /home/user/projekt
Commit range: abc1234..def5678
Dokumentace: /home/user/projekt/docs/logic/
```

### Možnost C – Bitbucket / GitHub PR
```
Použij skill code-logic-diff.
PR diff soubor: /home/user/pr-1234.diff
Dokumentace: /home/user/projekt/docs/logic/
```

### Volitelné parametry:
- **PR popis / commit message** – velmi cenný kontext o záměru změny
- **Jméno autora / ticket** – pro changelog v dokumentaci

---

## Výstup

Skill produkuje **minimální sadu změn**:

```
docs/logic/
  _diff-changelog.md          ← Přidán záznam o aktualizaci (append)
  auth/
    session.md                ← Aktualizována dotčená sekce
  notifications/
    email.md                  ← Nový dokument (pokud PR přidal nový modul)
```

Nikdy nemění soubory, které PR nezasáhl.

---

## Jak skill funguje – přehled kroků

```
1. PARSE DIFF     → Pochop co se v kódu změnilo
2. DOPAD          → Identifikuj dotčené dokumenty
3. ANALÝZA ZMĚN   → Pochop záměr a logiku změny
4. NÁVRH ÚPRAV    → Navrhni konkrétní dokumentační změny
5. KONZULTACE     → Prezentuj návrh, čekej na potvrzení
6. ZÁPIS          → Proveď schválené změny
7. CHANGELOG      → Zapiš záznam do _diff-changelog.md
```

Detailní postup pro každý krok viz `references/diff-process.md`.

---

## Klíčové principy

### Minimální zásah
Měň jen dokumenty dotčené difem. Neopravuj jiné věci, které si všimneš.
Pokud najdeš nesouvisející problém, zapiš ho jako poznámku do changelogu.

### Záměr nad implementací
PR popis a commit message jsou zlatý důl – použij je k pochopení záměru změny.
Kód ukazuje *jak*, PR popis ukazuje *proč*.

### Nejistota → konzultace, ne tiché rozhodnutí
Pokud není jasné, jak změnu dokumentovat, prezentuj možnosti uživateli.
Nikdy nepiš dokumentaci, která si není jistý.

### Každá změna má stopu
Každý běh skillu zanechá záznam v `_diff-changelog.md`. To umožňuje
sledovat historii dokumentace v čase.

### Granularita na úrovni sekcí
PR obvykle mění jen část modulu. Přepisuj konkrétní sekci dokumentu,
ne celý dokument. Zachovej co PR nezměnil.

---

## Reference dokumenty

Přečti si tyto soubory před zahájením:

- `references/diff-process.md` – detailní postup krok za krokem
- `references/diff-reading-guide.md` – jak číst a interpretovat diff
- `references/impact-mapping.md` – jak mapovat změny kódu na dokumenty
- `references/changelog-format.md` – formát záznamu v changelogu

Sdílené reference:
- `../code-logic-extractor/references/doc-format.md` – šablona pro nové dokumenty
- `../code-logic-extractor/references/what-to-capture.md` – co dokumentovat

---

## Časté chyby, kterých se vyvaruj

- **Přepisovat celý dokument kvůli malé změně** – měň jen dotčenou sekci
- **Ignorovat PR popis** – je to nejcennější vstup pro pochopení záměru
- **Dokumentovat implementační detaily diffu** – piš co se změnilo pro uživatele
- **Přeskočit changelog** – každá změna musí mít stopu
- **Tiše opravovat nesouvisející věci** – pokud to PR nezměnil, nemeň to

---

## Integrace do CI/CD

Skill lze spouštět automaticky po merge PR. Doporučené nastavení:

```yaml
# Příklad GitHub Action / Bitbucket Pipeline trigger
on:
  pull_request:
    types: [closed]
    branches: [main]

# Vstup pro skill:
# - git diff oproti base branch
# - PR title + description jako kontext
# - cesta k docs/logic/
```

Viz `references/diff-process.md` sekce "Automatizované spouštění" pro detaily.

---

## Hotovo – co dál?

Po dokončení:
1. Zkontroluj `_diff-changelog.md` – je záznam kompletní?
2. Projdi změněné soubory – odpovídají záměru PR?
3. Commitni změny dokumentace spolu s kódovými změnami (nebo jako follow-up commit)
4. Pokud PR přidal větší novou feature, zvaž spuštění `user-doc-generator`
