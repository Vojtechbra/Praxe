# What to Capture – Co zachytit a co vynechat

Tento dokument pomáhá rozhodnout, co je hodnotné dokumentovat a co přeskočit.
Špatné rozhodnutí vede buď k přehlcené dokumentaci plné šumu, nebo k nedostatečné.

---

## ✅ ZACHYŤ – Vždy dokumentuj

### Byznysová logika
Co systém dělá z pohledu uživatele nebo byznysu. Pravidla, podmínky, limity.
- Validační pravidla ("Email musí být unikátní v rámci organizace")
- Business podmínky ("Objednávku lze zrušit do 24 hodin od vytvoření")
- Limity a kvóty ("Uživatel může mít max. 5 aktivních projektů")
- Výpočetní pravidla ("Cena se vypočítá jako součet položek minus sleva")

### Datové toky a procesy
Jak data putují systémem od vstupu k výstupu.
- Co spouští proces (trigger: API call, event, cron, user action)
- Krok-za-krokem průchod dat systémem
- Kde se data mění, ukládají, odesílají

### Datové struktury a jejich stavový prostor
Důležité entity a jejich atributy.
- Klíčové atributy entit (ne nutně všechny)
- Stavové hodnoty a jejich přechody ("co se musí stát, aby uživatel přešel z 'pending' do 'active'")
- Vztahy mezi entitami

### Závislosti a integrace
Co systém potřebuje zvenčí.
- Volání externích API a co se s výsledky dělá
- Závislosti na jiných interních modulech
- Co závisí na tomto modulu

### Chybové stavy
Co se stane, když něco selže.
- Jak systém reaguje na chyby (retry, fallback, notifikace)
- Jaké chybové stavy jsou pro uživatele relevantní
- Kde je chyba logována nebo reportována

### Konfigurace ovlivňující chování
Nastavení, která mění, jak systém funguje.
- Feature flagy
- Konfigurační hodnoty s byznysovým dopadem
- Prostředí-specifické chování (dev vs. prod)

---

## ⚠️ ZACHYŤ S OPATRNOSTÍ – Dokumentuj jen pokud přidává hodnotu

### Technické detaily implementace
Dokumentuj jen pokud jsou neobvyklé nebo mají dopad na chování systému.
- ✅ "Používáme optimistic locking kvůli souběžným úpravám"
- ❌ "Funkce používá forEach místo map"

### Výkonnostní optimalizace
Jen pokud ovlivňují chování viditelné uživateli.
- ✅ "Výsledky jsou cachovány na 5 minut, proto se změny projeví se zpožděním"
- ❌ "Dotaz používá index pro rychlejší vyhledávání"

### Historické rozhodnutí
Jen pokud vysvětlují neintuitivní současné chování.
- ✅ "Toto pole existuje kvůli zpětné kompatibilitě s verzí 1.x"
- ❌ "Původně jsme chtěli použít GraphQL"

---

## ❌ VYNECH – Nedokumentuj

### Zřejmé věci
Vše, co je jasné z názvu nebo standardní konvence.
- CRUD operace bez zvláštní logiky ("vytvoří záznám, uloží do DB")
- Standardní validace ("zkontroluje, zda email není prázdný")
- Pomocné utility bez byznysové logiky

### Čistě technické detaily
- Konkrétní SQL dotazy (pokud nemají zvláštní logiku)
- Implementace algoritmů (pokud nejsi tech-doc, ne user-doc)
- Refaktoring a cleanup kód
- Logging a monitoring setup (pokud není pro uživatele relevantní)

### Mrtvý kód
- Kód označený jako deprecated bez náhrady
- Zakomentovaný kód
- Feature flagy, které jsou vždy false

### Interní vývojářské poznámky
- TODO komentáře vývojářů (pokud neovlivňují funkci)
- Hacky a workaroundy bez dopadu na chování
- Poznámky o technickém dluhu

---

## 🤔 Jak se rozhodnout v nejasných případech

Polož si tyto otázky:

1. **Ovlivňuje to, co uživatel může nebo nemůže dělat?**
   → Ano = zachyť. Ne = pravděpodobně vynech.

2. **Bylo by to překvapením pro nového vývojáře?**
   → Ano = zachyť. Ne = zřejmé = vynech.

3. **Změnilo by se chování systému, kdyby se to odstranilo?**
   → Ano = zachyť. Ne = vynech.

4. **Pomůže to porozumět, PROČ systém funguje tak jak funguje?**
   → Ano = zachyť záměr. Ne = vynech.

---

## Signály v kódu, které stojí za pozornost

Tyto vzory v kódu obvykle signalizují důležitou logiku:

| Signál v kódu | Co pravděpodobně znamená |
|---------------|--------------------------|
| `if (role === 'admin')` | Řízení přístupu – zachyť |
| `throw new Error(...)` | Chybový stav – zachyť |
| `await externalApi.call(...)` | Integrace – zachyť |
| `transaction(() => {...})` | Atomická operace – zachyť záměr |
| `cache.set(key, value, ttl)` | Cachování s dopadem na freshness – zachyť |
| `// TODO:` | Záměrně nedokončeno – zachyť pokud ovlivňuje funkci |
| `@deprecated` | Starý kód – vynech nebo poznamenej |
| `Math.random()` | Nedeterministické chování – zachyť |
| `Date.now()` | Časově závislé chování – zachyť |
| Konstanty jako `MAX_RETRY = 3` | Business limit – zachyť |

---

## Jak zacházet s kódem, kterému nerozumíš

1. **Přečti testy** – unit testy ukazují, jaké chování se očekává
2. **Přečti git historii komentářů** (pokud je dostupná) – může vysvětlit záměr
3. **Podívej se na volající kód** – jak se modul používá napovídá, co dělá
4. **Pokud stále nevíš** – označ `<!-- TODO: vyžaduje ruční ověření -->` a popiš, co je nejasné

Nikdy nepředpokládej logiku, které si nejsi jistý. Raději vynech a označ.
