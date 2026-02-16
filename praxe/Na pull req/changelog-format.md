# Changelog Format – Formát záznamu v _diff-changelog.md

`_diff-changelog.md` je append-only soubor – každý běh skillu přidá nový záznam
na začátek souboru. Nikdy neupravuj existující záznamy.

---

## Struktura souboru

```markdown
# Documentation Changelog

<!-- Záznamy jsou řazeny od nejnovějšího po nejstarší -->

---

[nejnovější záznam]

---

[starší záznam]

---
```

---

## Šablona záznamu

```markdown
## [YYYY-MM-DD] [PR/Commit reference]

**Typ**: PR update | commit update | auto | manual
**Zdroj**: PR #1234 "Název PR" | commit abc1234 "Commit message" | [manuální]
**Autor**: [jméno autora PR/commitu pokud dostupné]
**Skill verze**: code-logic-diff

### Změny v dokumentaci

**Aktualizováno** (N souborů):
- `auth/session.md` – sekce "Délka session": hodnota 24h → 48h
- `payments/limits.md` – přidán limit pro bulk platby (max 1000 položek)

**Přidáno** (N souborů):
- `notifications/email.md` – nový dokument pro email notifikace

**Odstraněno** (N sekcí):
- `integrations/legacy.md` – sekce "Stripe V1 webhooks" (Stripe V1 odstraněn z kódu)

**Přeskočeno** (bez dopadu na dokumentaci):
- `src/auth/session.test.ts` – testovací soubor
- `src/utils/date-helpers.ts` – interní utility

### Poznámky

[Volitelné poznámky – nesouvisející problémy, doporučení pro budoucí update]

Nalezen nesouvisející problém: `auth/login.md` zmiňuje zastaralý parametr `remember_me`
který v kódu již neexistuje. Doporučuji spustit `code-logic-rewrite` na oblast `auth/`.
```

---

## Pravidla pro psaní záznamů

### Buď konkrétní v popisu změn
❌ `auth/session.md – aktualizováno`
✅ `auth/session.md – sekce "Délka session": hodnota 24h → 48h`

### U přidaných dokumentů uveď co pokrývají
❌ `notifications/email.md – přidáno`
✅ `notifications/email.md – email notifikace: triggery, šablony, retry logika`

### Přeskočené soubory uveď vždy s důvodem
❌ `src/utils/date-helpers.ts – přeskočeno`
✅ `src/utils/date-helpers.ts – přeskočeno (interní utility, žádný dopad na logiku)`

### Tag [AUTO] pro automatizované běhy
Pokud skill běžel bez interaktivní konzultace (CI/CD):
```markdown
**Typ**: auto
```
Přidej také poznámku pokud byly nějaké UNCLEAR položky přeskočeny:
```markdown
**Přeskočeno kvůli nejasnosti** (vyžaduje ruční řešení):
- `exports/pdf.md` – kód pro PDF export nenalezen v dostupném repozitáři
```

---

## Příklad kompletního záznamu

```markdown
## [2025-01-15] PR #1234

**Typ**: PR update
**Zdroj**: PR #1234 "feat: extend session TTL and add refresh capability"
**Autor**: jan.novak
**Skill verze**: code-logic-diff

### Změny v dokumentaci

**Aktualizováno** (2 soubory):
- `auth/session.md` – sekce "Délka session": hodnota 24h → 48h dle SESSION_TTL
- `auth/session.md` – přidána sekce "Refresh session" popisující nový flow

**Přidáno** (0 souborů)

**Odstraněno** (0 sekcí)

**Přeskočeno** (3 soubory bez dopadu na dokumentaci):
- `src/auth/session.test.ts` – testovací soubor
- `src/config/constants.ts` – hodnota pokryta výše
- `package.json` – verze závislostí bez dopadu na logiku

### Poznámky

Žádné.
```

---

## Jak přidat nový záznam (append na začátek)

```markdown
# Documentation Changelog

<!-- Záznamy jsou řazeny od nejnovějšího po nejstarší -->

---

## [2025-01-20] PR #1238          ← NOVÝ ZÁZNAM
...

---

## [2025-01-15] PR #1234          ← EXISTUJÍCÍ ZÁZNAMY
...

---
```

Vždy přidávej na začátek souboru, hned za header a první `---`.
