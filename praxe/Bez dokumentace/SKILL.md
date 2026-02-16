---
name: code-logic-extractor
description: >
  Extrahuje logiku systému z kódu a generuje strukturovanou technickou dokumentaci
  ve formátu Markdown. Používej tento skill, když chceš zdokumentovat existující
  kódovou základnu od nuly (zelená louka) – bez předchozí dokumentace.
  Výstupem jsou .md soubory vhodné jako vstup pro generování uživatelské dokumentace.
---

# Code Logic Extractor – Zelená louka

Tento skill provede Claude Code procesem analýzy kódové základny a vytvoření
strukturované technické dokumentace od nuly.

## Kdy použít tento skill

- Repozitář nemá žádnou technickou dokumentaci
- Chcete vytvořit dokumentaci jako základ pro uživatelský manuál
- Potřebujete zmapovat architekturu systému, která není nikde popsána

Pro případ, kdy dokumentaci **máš a chceš ji přepsat**, použij skill `code-logic-rewrite`.
Pro dokumentaci **z PR nebo git diffu**, použij skill `code-logic-diff`.

---

## Vstup

Skill očekává přístup ke kódové základně. Předej mu:

1. **Cestu ke kořeni repozitáře** – absolutní nebo relativní cesta
2. **Výstupní adresář** – kam se uloží vygenerované `.md` soubory (výchozí: `docs/logic/`)
3. *(Volitelně)* **Oblast zájmu** – pokud nechceš dokumentovat celý repozitář, uveď konkrétní moduly nebo adresáře

Příklad spuštění v Claude Code:
```
Použij skill code-logic-extractor.
Kořen repozitáře: /home/user/projekt
Výstupní adresář: /home/user/projekt/docs/logic/
```

---

## Výstup

Skill vytvoří sadu `.md` souborů zrcadlící architekturu systému:

```
docs/logic/
  _index.md               ← Přehled architektury + mapa dokumentů
  _glossary.md            ← Slovník pojmů a zkratek z kódu
  [oblast-1]/
    overview.md           ← Co tato oblast dělá a proč existuje
    [modul-a].md
    [modul-b].md
  [oblast-2]/
    overview.md
    ...
```

Každý `.md` soubor obsahuje frontmatter s metadaty (viz `references/doc-format.md`).

---

## Jak skill funguje – přehled kroků

```
1. PRŮZKUM        → Zmapuj strukturu repozitáře
2. KATEGORIZACE   → Roztřiď soubory do logických oblastí
3. ANALÝZA        → Pochop logiku každého modulu
4. PSANÍ          → Napiš dokumentaci podle šablony
5. PROPOJENÍ      → Přidej křížové reference mezi dokumenty
6. INDEX          → Vytvoř _index.md a _glossary.md
```

Detailní postup pro každý krok viz `references/extraction-process.md`.

---

## Klíčové principy

### Piš pro lidi, ne pro stroje
Dokumentace má vysvětlovat **záměr a logiku**, ne opakovat kód.
❌ `Funkce iteruje přes pole a vrátí filtrovaný výsledek`
✅ `Filtruje neaktivní uživatele před odesláním notifikací`

### Zachovej konzistenci pojmů
Všechny pojmy z kódu (názvy tříd, stavů, akcí) zapisuj přesně tak, jak jsou v kódu.
Nepoužívej synonyma. Pokud pojmu nerozumíš, přidej ho do `_glossary.md` s otazníkem.

### Nepište o tom, co nevíš
Pokud logiku z kódu nelze bezpečně odvodit (chybí kontext, magie, side-effecty),
označ sekci tagem `<!-- TODO: vyžaduje ruční ověření -->` a pokračuj dál.

### Granularita
Jeden `.md` soubor = jeden logický celek (feature, subsystém, datový tok).
Není to nutně jeden soubor v kódu. Pokud je modul příliš velký, rozděl ho.
Pokud je příliš malý, slouč ho s příbuzným modulem.

---

## Reference dokumenty

Přečti si tyto soubory před zahájením extrakce:

- `references/extraction-process.md` – detailní postup krok za krokem
- `references/doc-format.md` – šablona a frontmatter pro každý .md soubor
- `references/what-to-capture.md` – co zachytit a co vynechat

---

## Časté chyby, kterých se vyvaruj

- **Dokumentovat implementaci místo logiky** – piš co a proč, ne jak přesně
- **Kopírovat jména funkcí jako nadpisy** – nadpis má popisovat záměr, ne název
- **Ignorovat error handling** – chybové stavy jsou součástí logiky
- **Vynechat závislosti** – každý modul má mít sekci se závislostmi
- **Vytvořit jeden gigantický soubor** – rozděl do smysluplné hierarchie

---

## Hotovo – co dál?

Po dokončení extrakce:
1. Zkontroluj `_index.md` – odpovídá skutečné architektuře?
2. Projdi soubory označené `TODO` – doplň s pomocí vývojáře
3. Commitem ulož dokumentaci do repozitáře
4. Předej jako vstup do skill `user-doc-generator` pro generování uživatelské dokumentace
