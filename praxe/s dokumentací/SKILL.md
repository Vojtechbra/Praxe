---
name: code-logic-rewrite
description: >
  Přepisuje existující technickou dokumentaci systému tak, aby odpovídala
  aktuálnímu stavu kódu. Analyzuje rozdíly mezi kódem a dokumentací, zachovává
  co je platné, opravuje co je zastaralé a doplňuje co chybí.
  Výstupem jsou přepsané .md soubory připravené pro generování uživatelské dokumentace.
---

# Code Logic Rewrite – Přepsání existující dokumentace

Tento skill provede Claude Code procesem porovnání existující dokumentace s kódem
a jejího kompletního přepsání do aktuálního stavu.

## Kdy použít tento skill

- Existující dokumentace je zastaralá a nevíš přesně co a o kolik
- Systém prošel větší refaktoringem nebo redesignem
- Chceš dokumentaci přenést do nového formátu (např. pro tento pipeline)
- Dokumentace existuje, ale je nesystematická a chceš ji sjednotit

Pro případ, kdy **žádnou dokumentaci nemáš**, použij skill `code-logic-extractor`.
Pro dokumentaci **z PR nebo git diffu** (malé inkrementální změny), použij skill `code-logic-diff`.

> ⚠️ Tento skill přepisuje dokumentaci **kompletně**. Pokud chceš zachovat
> původní soubory beze změny, nejdřív je zazálohuj nebo commitni do gitu.

---

## Vstup

Skill potřebuje přístup ke dvěma věcem zároveň:

1. **Kořen repozitáře** – zdrojový kód (absolutní nebo relativní cesta)
2. **Adresář s existující dokumentací** – stávající `.md` soubory
3. **Výstupní adresář** – kam se uloží přepsané soubory (může být stejný jako vstupní)
4. *(Volitelně)* **Oblast zájmu** – pokud chceš přepsat jen část dokumentace

Příklad spuštění v Claude Code:
```
Použij skill code-logic-rewrite.
Kořen repozitáře: /home/user/projekt
Existující dokumentace: /home/user/projekt/docs/logic/
Výstupní adresář: /home/user/projekt/docs/logic/
```

---

## Výstup

Skill produkuje **dva typy výstupu**:

### 1. Přepsaná dokumentace
Sada `.md` souborů ve stejné struktuře jako existující dokumentace,
ale s aktualizovaným obsahem:

```
docs/logic/
  _index.md               ← Aktualizovaný přehled
  _glossary.md            ← Aktualizovaný slovník
  _rewrite-report.md      ← Zpráva o změnách (co bylo zachováno/změněno/smazáno)
  [oblast-1]/
    overview.md
    [modul-a].md
    ...
```

### 2. Rewrite report (`_rewrite-report.md`)
Klíčový výstup – přehled všech provedených změn pro lidskou review:
- Co bylo **zachováno** beze změny
- Co bylo **aktualizováno** a proč
- Co bylo **přidáno** (nová logika v kódu bez dokumentace)
- Co bylo **odstraněno** (dokumentace bez odpovídajícího kódu)
- Co **vyžaduje ruční ověření** (nejasná situace)

---

## Jak skill funguje – přehled kroků

```
1. INVENTÁŘ DOC   → Zmapuj existující dokumentaci
2. INVENTÁŘ KÓDU  → Zmapuj aktuální stav kódu
3. DIFF ANALÝZA   → Porovnej doc vs kód, klasifikuj každou sekci
4. KONZULTACE     → Prezentuj plán změn, čekej na potvrzení
5. PŘEPSÁNÍ       → Přepiš dokumenty dle klasifikace
6. REPORT         → Vytvoř _rewrite-report.md
```

Detailní postup pro každý krok viz `references/rewrite-process.md`.

---

## Klíčové principy

### Zachovej co funguje
Pokud sekce dokumentace přesně odpovídá kódu, zkopíruj ji beze změny
a označ jako `[PRESERVED]` v reportu. Neměň co není rozbité.

### Klasifikuj před psaním
Nikdy nezačínej přepisovat bez předchozí analýzy. Každá sekce musí být
nejdřív klasifikována (viz `references/classification-guide.md`) a plán
změn musí být prezentován uživateli před zahájením přepsání.

### Nemaž bez potvrzení
Pokud dokumentace popisuje něco, co v kódu nenajdeš, **nepředpokládej**
že to bylo smazáno. Mohlo to být přesunuto, přejmenováno nebo je to v části
kódu, ke které nemáš přístup. Vždy označ jako `[NEJASNÉ]` a konzultuj.

### Piš pro lidi, ne pro stroje
Stejný princip jako v `code-logic-extractor` – dokumentuj záměr a logiku,
ne implementaci.

### Zachovej konzistenci pojmů z kódu
Pokud se kód přejmenoval (třída, stav, akce), aktualizuj pojmy v celé
dokumentaci konzistentně. Viz `_glossary.md`.

---

## Reference dokumenty

Přečti si tyto soubory před zahájením přepsání:

- `references/rewrite-process.md` – detailní postup krok za krokem
- `references/classification-guide.md` – jak klasifikovat jednotlivé sekce
- `references/doc-format.md` – šablona a frontmatter (sdílené s extractor skillem)
- `references/rewrite-report-format.md` – formát zprávy o změnách

Sdílené reference z `code-logic-extractor`:
- `../code-logic-extractor/references/what-to-capture.md` – co zachytit a co vynechat
- `../code-logic-extractor/references/doc-format.md` – pokud není lokální kopie

---

## Časté chyby, kterých se vyvaruj

- **Začít přepisovat bez analýzy** – vždy nejdřív diff, pak přepsání
- **Smazat dokumentaci pro nenalezenou logiku** – může být jen přesunuta
- **Ignorovat rewrite report** – je to klíčový výstup pro lidskou review
- **Přepsat vše i když je 90% platné** – zachovej co funguje
- **Ztratit kontext z původní dokumentace** – někdy vysvětluje záměr, který kód nezachycuje

---

## Hotovo – co dál?

Po dokončení přepsání:
1. Projdi `_rewrite-report.md` – zkontroluj sekce označené `[NEJASNÉ]`
2. Ověř s vývojáři `[VYŽADUJE OVĚŘENÍ]` položky
3. Commitni přepsanou dokumentaci do gitu s popisem změn
4. Předej jako vstup do skill `user-doc-generator` pro aktualizaci uživatelské dokumentace
