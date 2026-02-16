# Extraction Process – Detailní postup

Tento dokument popisuje přesný postup, který Claude Code následuje při extrakci
logiky z kódu na zelené louce.

---

## Krok 1: PRŮZKUM – Zmapuj repozitář

**Cíl**: Získej celkový přehled o struktuře a technologiích před čtením kódu.

### Co udělat:
1. Přečti `README.md`, `CONTRIBUTING.md`, případně `docs/` pokud existují
2. Prohlédni kořenový adresář – identifikuj hlavní složky (src, api, frontend, backend, lib, services…)
3. Prohlédni `package.json` / `requirements.txt` / `pom.xml` / jiný manifest závislostí
4. Identifikuj technologický stack (jazyk, frameworky, databáze)
5. Prohlédni konfigurační soubory (`.env.example`, `config/`, `settings.py`…)

### Výstup kroku:
Mentální (nebo zapsaný do scratchpadu) přehled:
- Hlavní technologie
- Přibližná velikost projektu (počet souborů, modulů)
- Kandidáti na hlavní logické oblasti

### Zastavení:
Pokud repozitář obsahuje více než ~50 souborů s kódem, **konzultuj s uživatelem**
rozsah extrakce. Nabídni možnosti:
- Celý repozitář (může trvat déle)
- Konkrétní oblasti (zadej seznam)
- Jen klíčové moduly (Claude navrhne na základě průzkumu)

---

## Krok 2: KATEGORIZACE – Roztřiď do logických oblastí

**Cíl**: Navrhni stromovou strukturu výstupní dokumentace.

### Co udělat:
1. Na základě průzkumu identifikuj 3–8 hlavních logických oblastí systému
   - Příklady: `autentizace`, `správa-uživatelů`, `platby`, `notifikace`, `api`, `frontend`
2. Ke každé oblasti přiřaď relevantní soubory/adresáře z repozitáře
3. Navrhni hierarchii – oblasti mohou mít pod-oblasti

### Pravidla kategorizace:
- Kategorizuj podle **funkce pro uživatele** nebo **doménové logiky**, ne podle technické vrstvy
  - ❌ `controllers/`, `models/`, `services/` (technické vrstvy)
  - ✅ `uživatelé/`, `objednávky/`, `platby/` (doménové oblasti)
- Pokud nejsi jistý, kam soubor patří, patří do oblasti, která ho **volá nebo používá**

### Výstup kroku:
Navrhnutá struktura adresářů `docs/logic/` (zatím jen mentálně nebo v scratchpadu).

---

## Krok 3: ANALÝZA – Pochop logiku každého modulu

**Cíl**: Pro každý plánovaný dokument přečti relevantní kód a pochop jeho záměr.

### Postup pro každý modul:
1. Přečti hlavní soubory přiřazené k modulu
2. Identifikuj:
   - **Co modul dělá** – jeho hlavní odpovědnost
   - **Proč existuje** – jaký problém řeší
   - **Vstupy a výstupy** – co přijímá, co vrací/mění
   - **Závislosti** – na čem závisí, co závisí na něm
   - **Datové struktury** – klíčové entity, jejich atributy a stavy
   - **Business rules** – podmínky, validace, limity
   - **Error stavy** – co se stane, když něco selže
   - **Side effects** – zápisy do DB, volání externích API, emitování eventů
3. Zapiš si poznámky do scratchpadu – přeformuluj vždy do uživatelského jazyka

### Tipy pro analýzu:
- Začni od vstupního bodu (API endpoint, UI akce, cron job) a sleduj tok dat
- Hledej komentáře v kódu – dávají kontext k záměru
- Testy (unit, integration) jsou skvělý zdroj informací o očekávaném chování
- Migrace databáze ukazují historii datového modelu

### Pokud kódu nerozumíš:
- Označ sekci `<!-- TODO: vyžaduje ruční ověření -->` s popisem, co je nejasné
- Nepředpokládej – raději vynech a označ

---

## Krok 4: PSANÍ – Napiš dokumentaci

**Cíl**: Pro každou oblast a modul vytvoř `.md` soubor podle šablony.

### Pořadí psaní:
1. Nejdřív `overview.md` pro každou hlavní oblast
2. Pak jednotlivé modulové dokumenty
3. Nakonec `_glossary.md` a `_index.md`

### Šablona:
Viz `references/doc-format.md` pro přesnou šablonu a frontmatter.

### Délka a hloubka:
- `overview.md`: 200–500 slov – přehled bez detailů
- Modulový dokument: 300–1000 slov – detailnější, ale stále srozumitelný
- Nekopíruj zdrojový kód do dokumentace (maximálně krátká ukázka pro ilustraci)

---

## Krok 5: PROPOJENÍ – Křížové reference

**Cíl**: Propoj dokumenty mezi sebou tam, kde spolu systémy interagují.

### Co propojit:
- Pokud modul A volá modul B → v dokumentu A přidej odkaz na B v sekci "Závislosti"
- Pokud modul sdílí datovou strukturu s jiným → odkaz na definici struktury
- Pokud flow začíná v jednom dokumentu a pokračuje v jiném → odkaz na pokračování

### Formát odkazů:
```markdown
Viz také: [Správa session](../autentizace/session.md)
```

---

## Krok 6: INDEX – Vytvoř přehledové soubory

**Cíl**: Vytvoř vstupní bod do celé dokumentace.

### `_index.md`:
- Stručný popis systému (2–3 věty)
- Tabulka nebo seznam všech oblastí s krátkým popisem (1 věta)
- Odkaz na každý `overview.md`
- Sekce "Jak číst tuto dokumentaci" – doporučené pořadí čtení

### `_glossary.md`:
- Abecedně seřazený seznam pojmů
- Pro každý pojem: definice v 1–2 větách, příklad použití v systému
- Technické zkratky, stavové hodnoty, role uživatelů
- Pojmy označené `?` jsou nejisté a vyžadují ověření

---

## Kontrolní seznam před odevzdáním

Před finalizací projdi tento seznam:

- [ ] Každý `.md` soubor má vyplněný frontmatter
- [ ] Existuje `_index.md` s mapou celé dokumentace
- [ ] Existuje `_glossary.md` s pojmy z kódu
- [ ] Každá oblast má `overview.md`
- [ ] Sekce TODO jsou označeny `<!-- TODO: vyžaduje ruční ověření -->`
- [ ] Žádný soubor nekopíruje kód doslova (max. krátké ukázky)
- [ ] Pojmy jsou konzistentní napříč dokumenty
- [ ] Každý modulový dokument má sekci "Závislosti"
