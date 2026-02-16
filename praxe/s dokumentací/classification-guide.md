# Classification Guide – Jak klasifikovat sekce dokumentace

Toto je hlavní rozhodovací dokument pro Krok 3 rewrite procesu.
Každá sekce nebo celý dokument musí dostat jednu ze šesti klasifikací.

---

## Přehled klasifikací

| Klasifikace | Zkratka | Barva v reportu | Akce |
|-------------|---------|-----------------|------|
| Zachováno | `[PRESERVED]` | ✅ zelená | Zkopíruj beze změny |
| Aktualizováno | `[UPDATED]` | 🔄 modrá | Přepiš zastaralé části |
| Přidáno | `[ADDED]` | ➕ žlutá | Napiš nový dokument |
| Odstraněno | `[REMOVED]` | 🗑️ červená | Přesuň do `_archived/` |
| Nejasné | `[UNCLEAR]` | ❓ šedá | Konzultuj s uživatelem |
| K ověření | `[VERIFY]` | ⚠️ oranžová | Zachovej s TODO tagem |

---

## ✅ `[PRESERVED]` – Zachováno beze změny

### Kdy použít:
Dokumentace **přesně odpovídá** aktuálnímu kódu. Žádná změna není potřeba.

### Kritéria:
- Popsané chování odpovídá tomu, co kód dělá
- Pojmy odpovídají aktuálním názvům v kódu
- Datové struktury, stavy a pravidla jsou stále platná
- Závislosti jsou aktuální

### Jak ověřit:
Projdi každou faktickou tvrzení v sekci a ověř ji v kódu. Pokud všechna sedí → `[PRESERVED]`.

### Příklady:
- ✅ Doc popisuje "Uživatel může mít role: admin, editor, viewer" a kód má přesně tyto tři role
- ✅ Doc popisuje přihlašovací flow ve 3 krocích a kód tyto kroky stále implementuje

### Akce:
Zkopíruj sekci/soubor beze změny. Aktualizuj pouze `commit` a `extracted_at` ve frontmatter.

---

## 🔄 `[UPDATED]` – Aktualizovat

### Kdy použít:
Dokumentace existuje, ale **část z ní je zastaralá** nebo nepřesná.
Kód je dostatečně jasný na to, aby bylo možné dokumentaci opravit.

### Kritéria:
- Některá fakta v dokumentaci se změnila (jiné hodnoty, nové/odebrané kroky)
- Pojmy nebo názvy byly přejmenovány
- Přibyla nebo ubyly závislosti
- Chybí popis nové funkcionality přidané ke stávajícímu modulu

### Subklasifikace (pro report):
- `[UPDATED:minor]` – kosmetické změny, doplnění informací
- `[UPDATED:major]` – logika se výrazně změnila, přepsání větší části

### Příklady:
- 🔄 Doc říká "session trvá 24 hodin", kód má nyní `SESSION_TTL = 48 * 60 * 60`
- 🔄 Doc popisuje role "admin, editor, viewer", kód přidal roli "moderator"
- 🔄 Doc nezmiňuje nový chybový stav, který kód nově vrací

### Akce:
Přepiš pouze zastaralé části, zbytek zachovej. Viz Krok 5 v `rewrite-process.md`.

---

## ➕ `[ADDED]` – Přidat nový dokument

### Kdy použít:
V kódu existuje logika, pro kterou **neexistuje žádný dokumentační soubor**.

### Kritéria:
- Adresář nebo soubor v kódu bez odpovídajícího `.md` dokumentu
- Nová feature přidaná ke stávající oblasti, která není nikde popsána
- Nový integrační bod (API, event, databázová tabulka) bez dokumentace

### Příklady:
- ➕ Kód má `src/notifications/` ale žádný `notifications/` v docs
- ➕ Kód přidal `bulkImport()` funkci k `users` modulu, ale docs ji nezmiňují

### Akce:
Napiš nový dokument od nuly podle šablon z `doc-format.md`.
Postupuj jako při extrakci (viz `code-logic-extractor/references/extraction-process.md`).

---

## 🗑️ `[REMOVED]` – Odstranit

### Kdy použít:
Dokumentace popisuje logiku, která **prokazatelně neexistuje** v aktuálním kódu.
Musíš si být jistý, ne jen předpokládat.

### Kritéria pro jistotu (všechna musí platit):
- Kód, který dokumentace popisuje, v repozitáři není
- Název nebo cesta, na kterou dokumentace odkazuje, neexistuje
- Není zřejmý žádný přesun nebo přejmenování
- Dokumentace neodkazuje na externí systém nebo kód mimo repozitář

### ⚠️ Buď opatrný:
Pokud si nejsi 100% jistý → použij `[UNCLEAR]` místo `[REMOVED]`.

### Příklady:
- 🗑️ Doc popisuje `PaymentGatewayV1`, kód má pouze `PaymentGatewayV2` a V1 je nigde
- 🗑️ Doc popisuje feature flag `ENABLE_LEGACY_AUTH` která v kódu neexistuje
- 🗑️ Doc odkazuje na `src/integrations/old-crm/` která byla smazána

### Co NENÍ `[REMOVED]`:
- Doc popisuje věc, která je v kódu přejmenovaná → `[UPDATED]`
- Doc popisuje věc, která není v přístupné části kódu → `[UNCLEAR]`

### Akce:
Přesuň soubor do `_archived/[původní-cesta]`. Nikdy nemaž natvrdo.

---

## ❓ `[UNCLEAR]` – Nejasné, konzultuj

### Kdy použít:
Dokumentace popisuje věc, kterou **nemůžeš najít v kódu**, ale nemáš jistotu,
zda byla odstraněna nebo jen přesunuta/přejmenována/je mimo dostupný kód.

### Kritéria:
- Kód, který dokumentace popisuje, v dostupném repozitáři není
- Věc mohla být přesunuta do jiného repozitáře nebo mikroservisy
- Věc mohla být přejmenována neobvyklým způsobem
- Dokumentace odkazuje na externí závislost nebo infrastrukturu
- Nemáš přístup k celému kódu (monorepo, privátní závislosti)

### Příklady:
- ❓ Doc popisuje `AuditService`, v kódu není – ale projekt má 3 repozitáře a máš přístup jen k jednomu
- ❓ Doc popisuje chování při "maintenance mode" – kód na to nemá zřejmou logiku, ale feature může být v infrastruktuře

### Akce:
1. Označ v plánu změn jako `[UNCLEAR]` s popisem situace
2. V Kroku 4 konzultuj s uživatelem
3. Dle odpovědi překlasifikuj na `[REMOVED]`, `[PRESERVED]` nebo `[VERIFY]`

---

## ⚠️ `[VERIFY]` – K ověření, zachovej s varováním

### Kdy použít:
Kód a dokumentace **si neodpovídají**, ale kód je příliš nejasný na to,
aby bylo možné dokumentaci spolehlivě přepsat. Nebo dokumentace obsahuje
kontext a záměr, který v kódu není viditelný.

### Kritéria:
- Kód se výrazně změnil, ale záměr změny není zřejmý
- Dokumentace obsahuje byznysová pravidla, která nelze ověřit z kódu
- Kód je obfuskovaný, minimálně komentovaný, nebo obsahuje magic constants
- Sekce popisuje záměr nebo historický kontext, který není v kódu

### Příklady:
- ⚠️ Doc říká "Uživatel nesmí mít více než 3 concurrent session kvůli licenčním podmínkám" – kód má limit 3, ale není jasné zda limit stále platí
- ⚠️ Kód prošel refaktoringem a metoda dělá něco jiného, ale není jasné jestli je to záměrné nebo bug

### Akce:
Zachovej původní obsah, přidej TODO komentář:
```markdown
<!-- TODO: vyžaduje ruční ověření
Situace: [popis proč je sekce nejasná]
Otázka pro vývojáře: [konkrétní otázka]
Poslední ověření: [datum původní dokumentace]
-->
[původní obsah]
```

---

## Rozhodovací strom

```
Je v kódu logika odpovídající dokumentaci?
│
├── ANO → Odpovídá dokumentace přesně?
│         ├── ANO → [PRESERVED]
│         └── NE  → Je kód dostatečně jasný pro přepsání?
│                   ├── ANO → [UPDATED]
│                   └── NE  → [VERIFY]
│
└── NE  → Je logika prokazatelně odstraněna z kódu?
          ├── ANO → [REMOVED]
          └── NE  → [UNCLEAR] → konzultuj → překlasifikuj
```

Pro kód bez dokumentace → vždy `[ADDED]`.

---

## Klasifikace na různých úrovních

Klasifikaci lze aplikovat na různé úrovni granularity:

- **Celý soubor** – pokud celý dokument odpovídá jedné klasifikaci
- **Sekce dokumentu** – pokud různé sekce jednoho dokumentu mají různou klasifikaci
- **Odstavec** – jen pokud ostatní granularity nestačí

Preferuj klasifikaci na úrovni celého souboru. Pokud soubor má smíšené klasifikace
(část `[PRESERVED]`, část `[UPDATED]`), klasifikuj celý soubor jako `[UPDATED:minor]`
nebo `[UPDATED:major]` a v přepsání uprav jen konkrétní sekce.
