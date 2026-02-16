# Rewrite Process – Detailní postup

Tento dokument popisuje přesný postup, který Claude Code následuje při přepsání
existující dokumentace. Pořadí kroků je závazné – nikdy nezačínej přepisovat
bez předchozí analýzy a potvrzení od uživatele.

---

## Krok 1: INVENTÁŘ DOC – Zmapuj existující dokumentaci

**Cíl**: Získej úplný přehled o tom, co existující dokumentace pokrývá.

### Co udělat:
1. Projdi všechny `.md` soubory v adresáři dokumentace
2. Pro každý soubor zaznamenej:
   - Cestu souboru
   - Název a typ (overview / modul / index / glossary / jiné)
   - Hlavní témata a sekce (stačí na úrovni nadpisů)
   - Datum poslední úpravy (z frontmatter nebo git blame pokud dostupné)
   - Zda má frontmatter a v jakém formátu
3. Vytvoř si interní seznam: `[soubor] → [co popisuje]`

### Výstup kroku:
Kompletní inventář existující dokumentace (interní, nezapisuj do souboru).

---

## Krok 2: INVENTÁŘ KÓDU – Zmapuj aktuální stav kódu

**Cíl**: Zjisti, co kód aktuálně dělá – nezávisle na dokumentaci.

### Co udělat:
Postupuj stejně jako Krok 1 a 2 z `code-logic-extractor/references/extraction-process.md`:
1. Přečti README, manifesty závislostí, konfigurační soubory
2. Prohlédni strukturu repozitáře
3. Identifikuj hlavní logické oblasti a moduly

### Výstup kroku:
Aktuální mapa kódu (interní, nezapisuj do souboru).

---

## Krok 3: DIFF ANALÝZA – Porovnej doc vs kód

**Cíl**: Pro každou část dokumentace a každý modul kódu urči vztah a klasifikaci.

### Postup:

#### 3a. Párování – co k čemu patří
Spáruj každý dokumentační soubor s odpovídajícím kódem:
- Dokument `auth/login.md` → soubory `src/auth/login.ts`, `src/auth/session.ts`
- Dokument `payments/overview.md` → adresář `src/payments/`
- Kód v `src/notifications/` → žádný dokument (chybí dokumentace)

#### 3b. Klasifikace každé sekce
Pro každý párovaný dokument (nebo sekci dokumentu) urči klasifikaci.
Viz `references/classification-guide.md` pro detailní kritéria.

Rychlý přehled klasifikací:

| Klasifikace | Situace | Akce |
|-------------|---------|------|
| `[PRESERVED]` | Doc odpovídá kódu | Zkopíruj beze změny |
| `[UPDATED]` | Doc zastaralý, kód jasný | Přepiš dle kódu |
| `[ADDED]` | Kód bez dokumentace | Napiš novou sekci |
| `[REMOVED]` | Doc bez kódu, kód jasně zrušen | Smaž sekci |
| `[UNCLEAR]` | Doc bez kódu, nejasné zda zrušen | Označ, konzultuj |
| `[VERIFY]` | Kód nejasný, doc může být správný | Označ, konzultuj |

#### 3c. Sestavení plánu změn
Vytvoř přehled změn ve formátu:

```
PLÁN ZMĚN:

ZACHOVÁNO (bez zásahu):
- auth/login.md – sekce "Přihlašovací flow" (odpovídá kódu)
- payments/overview.md – celý soubor (jen kosmetické změny v kódu)

AKTUALIZOVAT:
- auth/session.md – sekce "Délka session" (config se změnil z 24h na 48h)
- users/roles.md – přidána nová role "moderator" v kódu

PŘIDAT (nová logika bez dokumentace):
- notifications/ (nový modul, žádná dokumentace)
- users/bulk-import.md (nová feature)

SMAZAT (dokumentace bez kódu):
- integrations/stripe-v1.md (migrováno na Stripe v2, kód smazán)

NEJASNÉ (vyžaduje konzultaci):
- exports/pdf.md – nenalezen odpovídající kód, ale mohl být přesunut
- admin/audit-log.md – kód přítomen, ale značně změněn, nejasný záměr
```

---

## Krok 4: KONZULTACE – Prezentuj plán, čekej na potvrzení

**Cíl**: Před jakýmkoliv zápisem získej souhlas uživatele s plánem změn.

### Co udělat:
1. Prezentuj plán změn z Kroku 3c uživateli
2. Zdůrazni zejména:
   - Soubory označené `[REMOVED]` – budou smazány
   - Soubory označené `[UNCLEAR]` – potřebují odpověď
3. Zeptej se:
   - "Souhlasíš s tímto plánem?"
   - "Jak mám naložit s [UNCLEAR] položkami?" (nabídni možnosti)
   - "Chceš přeskočit nebo upravit něco z plánu?"

### Možné odpovědi na UNCLEAR:
- "Smaž to" → překlasifikuj na `[REMOVED]`
- "Zachovej to" → překlasifikuj na `[PRESERVED]` nebo `[VERIFY]`
- "Nevím, označ jako TODO" → překlasifikuj na `[VERIFY]`, přidej TODO tag

### Pokračuj až po explicitním potvrzení.
Pokud uživatel neodpoví nebo potvrzení není jasné, zeptej se znovu.

---

## Krok 5: PŘEPSÁNÍ – Přepiš dokumenty dle klasifikace

**Cíl**: Provést všechny schválené změny.

### Pořadí přepsání:
1. Nejdřív zpracuj `[PRESERVED]` – zkopíruj (nebo ponech) beze změny
2. Pak `[UPDATED]` – přepiš zastaralé sekce
3. Pak `[ADDED]` – napiš nové dokumenty (postupuj jako extractor)
4. Pak `[REMOVED]` – smaž nebo archivuj (viz níže)
5. Nakonec `[UNCLEAR]` / `[VERIFY]` – přidej TODO tagy

### Jak mazat dokumentaci (`[REMOVED]`):
- Pokud výstupní adresář = vstupní adresář: přesuň soubor do `_archived/`
  - Nikdy nemaž natvrdo – archivuj pro případ, že to bylo chybné rozhodnutí
- Pokud výstupní adresář je jiný: prostě soubor nevytvářej

### Jak psát `[UPDATED]` sekce:
1. Načti původní sekci
2. Identifikuj konkrétní část, která je zastaralá
3. Přepiš pouze tuto část, zbytek zachovej
4. Aktualizuj frontmatter (`commit`, `extracted_at`, `confidence`)

### Jak psát `[ADDED]` dokumenty:
Postupuj podle šablon z `references/doc-format.md` a principů z
`code-logic-extractor/references/extraction-process.md` Kroky 3–5.

### Jak značit `[VERIFY]` sekce:
```markdown
<!-- TODO: vyžaduje ruční ověření
Situace: [popis proč je sekce nejasná]
Otázka: [konkrétní otázka na vývojáře]
Původní obsah zachován níže.
-->

[původní obsah sekce]
```

---

## Krok 6: REPORT – Vytvoř _rewrite-report.md

**Cíl**: Dokumentuj všechny provedené změny pro lidskou review.

### Co udělat:
Po dokončení všech změn vytvoř `_rewrite-report.md` v kořeni výstupního adresáře.

Viz `references/rewrite-report-format.md` pro přesnou šablonu.

### Klíčové součásti reportu:
- Datum a commit, ze kterého byla extrakce provedena
- Souhrn změn (počty: zachováno / aktualizováno / přidáno / smazáno / k ověření)
- Detailní seznam změn s odůvodněním
- Sekce věcí k ověření s konkrétními otázkami

---

## Kontrolní seznam před odevzdáním

- [ ] Plán změn byl prezentován a potvrzen uživatelem
- [ ] Všechny `[PRESERVED]` sekce jsou beze změny
- [ ] Všechny `[UPDATED]` soubory mají aktualizovaný frontmatter
- [ ] Smazané soubory jsou v `_archived/`, ne natvrdo smazané
- [ ] `[VERIFY]` sekce mají TODO komentáře s konkrétními otázkami
- [ ] `_rewrite-report.md` existuje a je kompletní
- [ ] `_index.md` a `_glossary.md` jsou aktualizovány
- [ ] Pojmy jsou konzistentní napříč všemi dokumenty
