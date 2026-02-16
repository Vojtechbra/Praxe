# Rewrite Report Format – Formát zprávy o změnách

`_rewrite-report.md` je povinný výstup každého přepsání dokumentace.
Slouží jako přehled pro lidskou review a jako audit trail změn.

---

## Šablona `_rewrite-report.md`

```markdown
---
title: "Rewrite Report"
type: rewrite-report
generated_at: "YYYY-MM-DD"
source_commit: "abc1234"
previous_doc_version: "def5678"   # commit původní dokumentace (pokud znáš)
rewrite_scope: full | partial     # full = celá dokumentace, partial = vybrané oblasti
---

# Rewrite Report – [Název systému]

Přepsání provedeno dne YYYY-MM-DD z commitu `abc1234`.

## Souhrn

| Klasifikace | Počet souborů | Počet sekcí |
|-------------|---------------|-------------|
| ✅ Zachováno | N | N |
| 🔄 Aktualizováno | N | N |
| ➕ Přidáno | N | – |
| 🗑️ Odstraněno | N | – |
| ⚠️ K ověření | N | N |
| ❓ Nejasné (vyřešeno) | N | N |
| **Celkem** | **N** | **N** |

## ✅ Zachováno beze změny

Tyto soubory nebo sekce odpovídají kódu a nebyly upraveny.

- `auth/login.md` – celý soubor
- `payments/overview.md` – sekce "Přehled", "Závislosti"
- ...

## 🔄 Aktualizováno

### `auth/session.md` · [UPDATED:minor]
**Co se změnilo**: Sekce "Délka session" – hodnota změněna z 24h na 48h dle `SESSION_TTL` v konfiguraci.
**Kde v kódu**: `src/config/auth.ts:12`

### `users/roles.md` · [UPDATED:major]
**Co se změnilo**: Přidána nová role `moderator` s popisem oprávnění. Aktualizována tabulka rolí.
Sekce "Přiřazení rolí" přepsána – flow se změnil, nyní přes admin panel místo přímého DB zápisu.
**Kde v kódu**: `src/users/roles.ts`, `src/admin/role-management.ts`

## ➕ Přidáno

### `notifications/overview.md` · [ADDED]
**Proč**: Modul `src/notifications/` neměl žádnou dokumentaci.
**Pokrývá**: Email notifikace, in-app notifikace, preference uživatele, retry logika.

### `users/bulk-import.md` · [ADDED]
**Proč**: Nová feature v `src/users/bulk-import.ts` bez dokumentace.

## 🗑️ Odstraněno (archivováno)

### `integrations/stripe-v1.md` · [REMOVED]
**Důvod**: Kód pro Stripe V1 (`src/integrations/stripe-v1/`) byl smazán v commitu `xyz789`.
Systém nyní používá výhradně Stripe V2.
**Archivováno do**: `_archived/integrations/stripe-v1.md`

## ⚠️ K ověření – vyžaduje ruční kontrolu

Tyto sekce obsahují nejistý obsah. Soubory jsou zachovány, ale označeny TODO tagem.

### `exports/pdf.md` – sekce "Konfigurace šablony"
**Situace**: Kód pro PDF export prošel výrazným refaktoringem, ale záměr konfigurace
šablony není z kódu zřejmý. Dokumentace může být stále platná.
**Otázka pro vývojáře**: Je konfigurace šablony v `PdfConfig` stále řízena těmito parametry,
nebo se přešlo na jiný mechanismus?
**Soubor**: `exports/pdf.md` (TODO tag na řádku 34)

### `admin/audit-log.md` – sekce "Retention policy"
**Situace**: Dokumentace popisuje 90denní retention policy, ale v kódu není jasné,
kde je tato hodnota definována.
**Otázka pro vývojáře**: Kde je retenční politika configurována? Je stále 90 dní?
**Soubor**: `admin/audit-log.md` (TODO tag na řádku 67)

## Poznámky a doporučení

Volitelná sekce pro obecné poznámky k přepsání:
- Doporučení pro budoucí udržování
- Oblasti, kde je dokumentace stále slabá
- Technický dluh v dokumentaci

---

*Report vygenerován skillem `code-logic-rewrite`*
```

---

## Pokyny pro vyplnění reportu

### Sekce Souhrn
Vyplň tabulku přesným počtem. Každý soubor a každá sekce se počítá zvlášť.
"Sekce" = H2 nebo H3 nadpis v dokumentu.

### Sekce Aktualizováno
Pro každý aktualizovaný soubor uveď:
- Název souboru (jako odkaz pokud možno)
- Subklasifikaci `[UPDATED:minor]` nebo `[UPDATED:major]`
- Konkrétní co se změnilo (ne obecné "aktualizováno")
- Odkaz na místo v kódu (soubor a řádek pokud znáš)

### Sekce K ověření
Toto je nejdůležitější sekce pro uživatele.
Pro každou položku uveď:
- Konkrétní situaci (proč je nejasné)
- **Konkrétní otázku** pro vývojáře (ne obecnou)
- Kde v souboru je TODO tag (řádek)

### Délka reportu
Report by měl být stručný ale úplný. Cíl je, aby vývojář mohl report projít
za 5–10 minut a ví přesně, co zkontrolovat.

---

## Příklad špatného vs. dobrého záznamu v reportu

### ❌ Špatně:
```
### auth/session.md
Aktualizováno – opraveny nepřesnosti.
```

### ✅ Dobře:
```
### `auth/session.md` · [UPDATED:minor]
**Co se změnilo**: Sekce "Délka session" – hodnota změněna z 24h na 48h.
**Kde v kódu**: `src/config/auth.ts:12` (konstanta SESSION_TTL)
```

Konkrétnost je klíčová – report slouží jako audit trail pro budoucí reference.
