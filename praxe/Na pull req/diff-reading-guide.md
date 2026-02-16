# Diff Reading Guide – Jak číst a interpretovat diff

Tento dokument učí, jak extrahovat smysluplné informace z git diffu nebo
patch souboru pro účely aktualizace dokumentace.

---

## Anatomie unified diffu

```diff
diff --git a/src/auth/session.ts b/src/auth/session.ts   ← hlavička: který soubor
index abc1234..def5678 100644                              ← git metadata
--- a/src/auth/session.ts                                  ← původní verze
+++ b/src/auth/session.ts                                  ← nová verze

@@ -12,7 +12,8 @@ export class SessionManager {           ← kontext: kde v souboru
   private readonly SESSION_TTL = 86400;  // 24 hours      ← odebráno (-)
+  private readonly SESSION_TTL = 172800; // 48 hours      ← přidáno (+)
+  private readonly REFRESH_THRESHOLD = 3600; // 1 hour    ← přidáno (+)

   async validateSession(token: string): Promise<boolean> {
     const session = await this.db.findSession(token);
-    return session && !this.isExpired(session);           ← odebráno
+    if (!session) return false;                           ← přidáno
+    if (this.isExpired(session)) {                        ← přidáno
+      await this.refreshIfPossible(session);              ← přidáno
+      return session.refreshed;                           ← přidáno
+    }                                                     ← přidáno
+    return true;                                          ← přidáno
   }
```

### Čtení hlavičky `@@`:
```
@@ -12,7 +12,8 @@ export class SessionManager {
      ^  ^   ^  ^    ^
      |  |   |  |    └── kontext: název funkce/třídy (velmi užitečné!)
      |  |   |  └── nová verze: začíná na řádku 12, má 8 řádků
      |  |   └── původní verze: začíná na řádku 12, má 7 řádků
      |  └── (záporné = původní)
      └── (kladné = nové)
```

Kontext za `@@` je nejcennější část – říká, ve které funkci nebo třídě se změna děje.

---

## Co z diffu zjistit pro dokumentaci

### 1. Jaká entita se změnila?

Hledej v diffu:
- Název třídy (`class SessionManager`)
- Název funkce/metody (`validateSession`, `refreshIfPossible`)
- Název konstanty (`SESSION_TTL`, `REFRESH_THRESHOLD`)
- Název datové struktury (interface, type, enum)
- Název endpointu (`router.get('/sessions/:id')`)

Toto mapuje na konkrétní sekci v dokumentaci.

### 2. Jak se změnila hodnota nebo chování?

Porovnej `-` a `+` řádky:

| Vzor v diffu | Dopad na dokumentaci |
|--------------|---------------------|
| Změna číselné konstanty | Aktualizuj konkrétní hodnotu |
| Přidání podmínky (`if`, `switch case`) | Nový chybový stav nebo pravidlo |
| Odebrání podmínky | Odebrání pravidla nebo stavu |
| Nová metoda/funkce | Nová funkcionalita – přidej sekci |
| Smazání metody/funkce | Odebrání funkcionality – smaž sekci |
| Přejmenování (`oldName` → `newName`) | Aktualizuj pojem v celé dokumentaci |
| Změna parametrů funkce | Aktualizuj popis vstupů/výstupů |
| Nový `throw new Error(...)` | Nový chybový stav |
| Změna databázového schématu | Aktualizuj popis datové struktury |
| Nový API endpoint | Nový bod integrace |

### 3. Jaký je záměr změny?

Záměr zjisti z těchto zdrojů (v pořadí spolehlivosti):

1. **PR description / title** – nejspolehlivější, píše ho autor
2. **Commit message** – druhý nejlepší zdroj
3. **Komentáře v kódu** přidané difem (`// TODO`, `// NOTE`, `// FIXME`)
4. **Název větve** (`feature/session-refresh`, `fix/session-expiry-bug`)
5. **Název ticket/issue** (`PROJ-1234`) – pokud máš přístup k ticketu

Bez záměru nemůžeš napsat dobrou dokumentaci. Pokud záměr není jasný,
v Kroku 5 (konzultace) se zeptej.

---

## Vzory diffu a jejich interpretace

### Vzor: Změna konstanty
```diff
-  private readonly MAX_RETRIES = 3;
+  private readonly MAX_RETRIES = 5;
```
**Interpretace**: Byznysové pravidlo – limit se změnil.
**Dopad na doc**: Aktualizuj konkrétní hodnotu v dokumentaci.

---

### Vzor: Nová podmínka / pravidlo
```diff
+  if (user.plan === 'free' && this.projectCount >= 3) {
+    throw new ProjectLimitExceededError();
+  }
```
**Interpretace**: Nové byznysové pravidlo – free uživatelé mají limit 3 projektů.
**Dopad na doc**: Přidej do sekce "Business pravidla" a "Chybové stavy".

---

### Vzor: Přejmenování
```diff
-  export enum UserStatus {
-    ACTIVE = 'active',
-    INACTIVE = 'inactive',
+  export enum UserStatus {
+    ENABLED = 'enabled',
+    DISABLED = 'disabled',
```
**Interpretace**: Stavové hodnoty přejmenovány.
**Dopad na doc**: Aktualizuj všechny výskyty `active`/`inactive` na `enabled`/`disabled`
v celé dokumentaci + glossary.

---

### Vzor: Nová metoda / feature
```diff
+  async refreshSession(token: string): Promise<Session> {
+    const session = await this.db.findSession(token);
+    if (!session || !this.isRefreshable(session)) {
+      throw new SessionNotRefreshableError();
+    }
+    const newToken = await this.tokenService.generate();
+    await this.db.updateSession(session.id, { token: newToken, refreshedAt: new Date() });
+    return { ...session, token: newToken };
+  }
```
**Interpretace**: Nová funcionalita – refresh session bez nového přihlášení.
**Dopad na doc**: Přidej novou sekci do `auth/session.md` popisující refresh flow.

---

### Vzor: Smazaná metoda
```diff
-  async legacyLogin(username: string, password: string): Promise<string> {
-    // ... implementace ...
-  }
```
**Interpretace**: Stará login metoda odstraněna.
**Dopad na doc**: Smaž odpovídající sekci z dokumentace.

---

### Vzor: Čistý refaktoring (bez dopadu na doc)
```diff
-  private checkExpiry(session: Session): boolean {
-    const now = Date.now();
-    return now > session.createdAt + this.SESSION_TTL * 1000;
+  private isExpired(session: Session): boolean {
+    return Date.now() > session.createdAt + this.SESSION_TTL * 1000;
```
**Interpretace**: Přejmenování interní privátní metody, chování stejné.
**Dopad na doc**: Žádný – interní implementace, nedokumentujeme.

---

### Vzor: Změna databázového schématu (migrace)
```diff
+  await queryRunner.addColumn('users', new TableColumn({
+    name: 'last_active_at',
+    type: 'timestamp',
+    isNullable: true,
+  }));
```
**Interpretace**: Nové pole v tabulce users.
**Dopad na doc**: Přidej `last_active_at` do popisu datové struktury User.

---

## Jak číst velký diff efektivně

Pokud PR mění desítky souborů:

1. **Začni od souborů s největšími změnami** (nejvíce `+/-` řádků)
2. **Přeskoč soubory se zřejmým nulový dopadem**: `*.test.ts`, `*.spec.js`,
   `package-lock.json`, `yarn.lock`, `*.css`, `*.scss`, `*.snap`
3. **Přečti PR popis jako první** – orientuje tě v tom, na co se zaměřit
4. **Hledej změny v public API** (exportované funkce, REST endpointy, události)
   – ty mají vždy větší dopad než interní změny
5. **Seskup změny podle modulu** – změny v `src/auth/` patří k `auth/` dokumentaci

---

## Signály, že diff je příliš velký pro tento skill

Přesáhni 500 změněných řádků nebo 20 změněných souborů s byznysovou logikou?
Zvažuj `code-logic-rewrite` místo `code-logic-diff`.

Konzultuj s uživatelem:
> "Tento PR obsahuje rozsáhlé změny ([N] souborů, [M] řádků). Doporučuji
> zvážit kompletní přepsání dokumentace pomocí `code-logic-rewrite` místo
> inkrementální aktualizace. Chceš pokračovat s diff skillem nebo přepnout?"
