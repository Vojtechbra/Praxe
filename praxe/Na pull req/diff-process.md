# Diff Process – Detailní postup

Tento dokument popisuje přesný postup zpracování git diffu nebo PR změn.
Pořadí kroků je závazné.

---

## Krok 1: PARSE DIFF – Pochop co se změnilo

**Cíl**: Získej strukturovaný přehled změn z diffu ještě předtím, než se podíváš
na dokumentaci.

### Formáty vstupu a jak je číst:

#### Git diff / patch soubor
Viz `references/diff-reading-guide.md` pro detailní návod na čtení diffu.
Stručně:
- `+` řádky = přidané, `-` řádky = odebrané
- `@@` bloky = kontext změny (název funkce, třídy)
- Názvy souborů v hlavičce `diff --git a/... b/...`

#### Commit range (`abc..def`)
Spusť `git diff abc..def` nebo `git log --oneline abc..def` pro přehled commitů.
Pak `git diff abc..def -- [soubor]` pro konkrétní soubory.

#### PR z Bitbucketu / GitHubu
PR diff soubor je standardní unified diff formát – čti stejně jako git diff.
Navíc využij PR title a description jako kontext záměru.

### Co z diffu extrahovat:

Pro každý změněný soubor zapiš:

```
SOUBOR: src/auth/session.ts
TYP ZMĚNY: modify | add | delete | rename
DOTČENÉ ČÁSTI: SessionManager class, validateSession(), SESSION_TTL constant
CHARAKTER ZMĚNY: config change | logic change | new feature | bug fix | refactor
STRUČNÝ POPIS: Prodloužení session TTL z 24h na 48h, přidání refresh logiky
```

### Klasifikace charakteru změny:

| Charakter | Příklady | Dopad na dokumentaci |
|-----------|----------|---------------------|
| `config change` | Změna konstanty, hodnoty configu | Aktualizace konkrétní hodnoty v doc |
| `logic change` | Změna podmínky, flow, pravidla | Aktualizace sekce popisující logiku |
| `new feature` | Nová třída, endpoint, funkce | Nová sekce nebo nový dokument |
| `bug fix` | Oprava chyby bez změny kontraktu | Obvykle bez dopadu na doc |
| `refactor` | Přejmenování, restrukturalizace bez změny chování | Aktualizace pojmů, odkazů |
| `delete` | Smazání funkce, modulu | Odstranění sekce z doc |
| `rename` | Přejmenování třídy, funkce, souboru | Aktualizace všech výskytů pojmu |

> ⚠️ `bug fix` – i oprava může mít dopad na dokumentaci, pokud buggy chování
> bylo dokumentováno jako "správné". Vždy zkontroluj.

### Výstup kroku:
Interní seznam změněných souborů s typem a charakterem změny.

---

## Krok 2: DOPAD – Identifikuj dotčené dokumenty

**Cíl**: Přeložit seznam změněných kódových souborů na seznam dokumentů, které je potřeba aktualizovat.

### Postup mapování:

1. Pro každý změněný kódový soubor najdi odpovídající dokumentační soubor(y)
2. Použij `_index.md` jako mapu – měl by obsahovat propojení kód ↔ dokumenty
3. Pokud `_index.md` nemá toto propojení, projdi frontmatter každého `.md` souboru
   a hledej `source_files:` pole (viz `doc-format.md`)
4. Pokud mapování nenajdeš, odhadni podle názvu oblasti a modulu

### Výsledky mapování:

```
MAPOVÁNÍ KÓDU NA DOKUMENTY:

src/auth/session.ts → auth/session.md (přímé mapování přes source_files)
src/notifications/email.ts → [NOVÝ] – žádný dokument neexistuje
src/utils/date-helpers.ts → [SKIP] – utility bez byznysové logiky
src/config/constants.ts → auth/session.md, payments/limits.md (sdílená konstanta)
```

### Pravidla pro SKIP:
Kódový soubor nemá dopad na dokumentaci pokud:
- Jde o čistý refaktoring bez změny chování (přejmenování interní proměnné)
- Jde o utility/helper funkce bez byznysové logiky
- Jde o změnu testů (testy nedokumentujeme, ale čteme je jako zdroj pravdy)
- Jde o změnu závislostí bez dopadu na chování (upgrade verze balíčku)

Viz `references/impact-mapping.md` pro rozhodovací strom.

### Výstup kroku:
Seznam dotčených dokumentů + typ dopadu (update / add / delete).

---

## Krok 3: ANALÝZA ZMĚN – Pochop záměr a logiku

**Cíl**: Pro každý dotčený dokument pochop, co přesně se změnilo a jak to
ovlivňuje dokumentovanou logiku.

### Postup pro každý dotčený dokument:

1. Přečti relevantní části diffu (ne celý diff – jen části týkající se tohoto dokumentu)
2. Přečti PR popis / commit message – to je záměr změny
3. Přečti aktuální verzi dokumentu – co říká a co bude potřeba změnit
4. Porovnej: co dokument říká vs. co kód nyní dělá

### Typy dopadů na dokument:

**Bodová změna** – konkrétní fakta se změnila (hodnota, název, počet kroků)
→ Přepiš konkrétní větu nebo odstavec

**Rozšíření** – nová funkcionalita přibyla k existujícímu modulu
→ Přidej novou sekci nebo odstavec

**Odebrání** – funkcionalita byla odstraněna
→ Smaž odpovídající sekci

**Přejmenování** – třída/stav/role byl přejmenován
→ Aktualizuj všechny výskyty pojmu v dokumentu + glossary

**Nový dokument** – přibyl nový modul nebo feature area
→ Napiš nový dokument od nuly (viz `doc-format.md`)

**Změna závislostí** – modul nyní závisí na jiném nebo přestal záviset
→ Aktualizuj sekci "Závislosti" v dotčených dokumentech

### Co když změna není dokumentovatelná?

Pokud je změna `bug fix` nebo čistý `refactor` bez dopadu na chování:
→ Zapiš do changelogu jako `[SKIP]` s odůvodněním, neprovádej změny v dokumentaci

---

## Krok 4: NÁVRH ÚPRAV – Připrav konkrétní změny

**Cíl**: Pro každý dotčený dokument připrav přesný návrh co změnit.

### Formát návrhu:

```
DOKUMENT: auth/session.md
SEKCE: "Délka session"
TYP ZMĚNY: bodová změna
PŮVODNÍ TEXT: "Session platí 24 hodin od přihlášení."
NAVRHOVANÝ TEXT: "Session platí 48 hodin od přihlášení."
ZDŮVODNĚNÍ: SESSION_TTL změněn z 86400 na 172800 v src/config/auth.ts:12

DOKUMENT: notifications/email.md
TYP ZMĚNY: nový dokument
OBSAH: Nový modul pro email notifikace – pokryje EmailService, retry logiku,
       šablony. Návrh struktury: [overview → triggery → šablony → retry → závislosti]
ZDŮVODNĚNÍ: Nový soubor src/notifications/email.ts bez odpovídající dokumentace
```

### Výstup kroku:
Kompletní plán úprav pro každý dotčený dokument.

---

## Krok 5: KONZULTACE – Prezentuj návrh, čekej na potvrzení

**Cíl**: Získej souhlas s plánem před zápisem. Vyřeš nejasnosti.

### Co prezentovat:
1. Stručný souhrn: kolik dokumentů bude dotčeno a jak
2. Pro každý dotčený dokument: typ změny a krátký popis
3. Zejména upozorni na:
   - Nové dokumenty (user musí vědět co vznikne)
   - Mazání sekcí (může být citlivé)
   - Nejasnosti (kde si nejsi jistý záměrem)

### Formát prezentace:

```
Na základě PR #1234 navrhuji tyto změny v dokumentaci:

AKTUALIZOVAT (2 soubory):
• auth/session.md – sekce "Délka session": hodnota 24h → 48h
• payments/limits.md – sekce "Transakční limity": přidán nový limit pro bulk platby

PŘIDAT (1 soubor):
• notifications/email.md – nový dokument pro email notifikace

PŘESKOČIT (2 soubory bez dopadu na dokumentaci):
• src/utils/date-helpers.ts – interní utility
• src/config/constants.ts – změna pouze hodnot, pokryta výše

Souhlasíš? Nebo chceš něco upravit?
```

### Kdy konzultovat i bez explicitní nejasnosti:
Vždy. I když je plán jasný – uživatel musí potvrdit před zápisem.

### Výjimka – automatizovaný režim:
Pokud je skill spuštěn z CI/CD bez interaktivního uživatele, přeskoč konzultaci
a proveď změny automaticky. Do changelogu zapiš `[AUTO]` tag.
Viz sekce "Automatizované spouštění" níže.

---

## Krok 6: ZÁPIS – Proveď schválené změny

**Cíl**: Implementuj schválený plán úprav.

### Pořadí zápisu:
1. Aktualizace existujících dokumentů (bodové změny, rozšíření, odebrání sekcí)
2. Přejmenování pojmů (včetně aktualizace glossary a cross-referencí)
3. Vytvoření nových dokumentů
4. Aktualizace `_index.md` pokud přibyl/ubyl dokument

### Jak provádět bodovou změnu:
1. Otevři soubor
2. Najdi konkrétní sekci / větu
3. Nahraď pouze změněnou část, zbytek zachovej beze změny
4. Aktualizuj frontmatter: `commit` na aktuální hash, `extracted_at` na dnešní datum

### Jak psát nový dokument:
Postupuj podle `../code-logic-extractor/references/doc-format.md` a
`../code-logic-extractor/references/extraction-process.md` Kroky 3–5.
Zaměř se pouze na to co přinesl diff – neprozkoumávej celý kodebase.

### Jak aktualizovat přejmenování:
1. Najdi všechny výskyty starého pojmu ve všech `.md` souborech
2. Nahraď konzistentně (i v glossary, i v cross-referencích)
3. Zkontroluj že žádný výskyt starého pojmu nezůstal

---

## Krok 7: CHANGELOG – Zapiš záznam

**Cíl**: Každý běh skillu zanechá stopu v `_diff-changelog.md`.

### Co zapsat:
Viz `references/changelog-format.md` pro přesnou šablonu.

Každý záznam obsahuje:
- Datum, PR/commit reference
- Stručný popis změn
- Seznam dotčených dokumentů
- Případné poznámky (co bylo přeskočeno, co vyžaduje ruční ověření)

---

## Automatizované spouštění (CI/CD)

Pokud je skill spuštěn automaticky bez interaktivního uživatele:

1. Přeskoč Krok 5 (konzultaci)
2. Proveď změny automaticky dle plánu
3. Přidej `[AUTO]` tag do changelog záznamu
4. **Při nejasnosti (UNCLEAR)**: nezapisuj nic pro tuto část, zapiš do changelogu
   jako `[SKIPPED:unclear]` s popisem – nechej na člověku

### Doporučená pipeline integrace:
```
merge PR → spusť skill → commit doc změny → PR review doc změn (volitelný)
```

Changelog slouží jako review artifact – tým vidí co se v dokumentaci změnilo.

---

## Kontrolní seznam před dokončením

- [ ] Všechny dotčené dokumenty jsou aktualizovány
- [ ] Žádný nedotčený dokument nebyl změněn
- [ ] Přejmenované pojmy jsou aktualizovány ve všech souborech + glossary
- [ ] `_index.md` je aktualizován pokud přibyly/ubyly dokumenty
- [ ] `_diff-changelog.md` obsahuje záznam tohoto běhu
- [ ] Frontmatter aktualizovaných souborů má nový `commit` a `extracted_at`
