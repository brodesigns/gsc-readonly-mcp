# CLAUDE.md

Diese Datei gibt Claude Code (claude.ai/code) Hinweise für die Arbeit in diesem Repository.

## Projektzweck

Read-only MCP-Server für die Google Search Console API. Bietet vier Tools:
`list_sites`, `list_sitemaps`, `search_analytics_query`, `inspect_url`.
Bewusst kein Schreibzugriff, nicht mal optional oder gated: kein
`submit_sitemap`, kein `delete_sitemap`. Grund laut README: Reaktion auf einen
Security-Review eines bestehenden Community-MCP-Servers für dieselbe API.
Dieses Projekt bleibt absichtlich klein, damit es sich in einer Sitzung
vollständig auditieren lässt. Jede neue Funktion, die Schreibzugriff bräuchte,
widerspricht dem Projektzweck.

## Tech Stack

- TypeScript, Node >= 20, ESM (`"type": "module"`, `moduleResolution: NodeNext`)
- `@modelcontextprotocol/sdk` für den MCP-Server
- `google-auth-library` (`GoogleAuth`) für Service-Account-Auth, Scope
  `webmasters.readonly`
- `zod` für Input-Schema-Validierung der Tools
- Vitest für Tests, `vi.mock` für die Auth-/HTTP-Schicht
- Nur diese drei Runtime-Dependencies, bewusst minimal gehalten

## Befehle

```bash
npm run build   # tsc, kompiliert src/ nach dist/
npm start        # node dist/index.js
npm test         # vitest run (alle Tests)
npx vitest run tests/gscClient.test.ts   # einzelne Testdatei
npx vitest run -t "listSites calls the sites endpoint"   # einzelner Test nach Name
```

Kein separates Lint-Script vorhanden.

## Architektur

- `src/auth.ts`: Singleton `getAuth()`, liest `GSC_SERVICE_ACCOUNT_KEY_FILE`
  aus der Umgebung, wirft klaren Fehler wenn nicht gesetzt.
- `src/gscClient.ts`: Alle HTTP-Aufrufe gegen zwei Google-APIs
  (`webmasters/v3` für Sites/Sitemaps/Analytics, `searchconsole.googleapis.com/v1`
  für URL Inspection). Jede Funktion holt sich den Auth-Client über
  `getAuth().getClient()` und ruft `client.request()` auf.
- `src/util.ts`: `defaultSiteUrl()` löst `site_url`-Parameter gegen
  `GSC_SITE_URL`-Fallback auf, wirft Fehler wenn keins von beiden gesetzt ist.
- `src/tools/*.ts`: Ein File pro MCP-Tool. Jedes registriert sich selbst via
  `registerXTool(server)` und ruft eine Funktion aus `gscClient.ts` auf.
  `src/index.ts` importiert und registriert alle vier Tools, dann Start über
  `StdioServerTransport`.
- Klare Schichtung: `index.ts` → `tools/*.ts` (Zod-Schema, Tool-Registrierung)
  → `gscClient.ts` (HTTP) → `auth.ts` (Auth-Client). Neue Tools folgen diesem
  Muster: Funktion in `gscClient.ts` ergänzen, dann `tools/neuesTool.ts`
  mit `registerNeuesTool(server)`, dann in `index.ts` registrieren.

## Tests

Tests mocken `../src/auth.js` (nicht die HTTP-Requests direkt) und prüfen, mit
welcher URL/Methode/Body `gscClient.ts` `client.request()` aufruft. Neue
`gscClient`-Funktionen sollten nach diesem Muster getestet werden: Mock für
`getAuth`/`getClient`, dann Assertion auf den `requestMock`-Aufruf.

## Gotchas

- **Property-URL-Format ist strikt.** Domain-Properties sehen aus wie
  `sc-domain:example.de`, URL-Prefix-Properties wie `https://example.de/`.
  Falsches Format schlägt fehl, teils still, teils mit Permission-Error, auch
  wenn der Service Account eigentlich Zugriff hat.
- **`search_analytics_query` braucht "Full"-Berechtigung** in Search Console,
  "Restricted" reicht für `list_sites`/`list_sitemaps`, aber nicht für die
  Analytics-Query.
- Imports in `src/` immer mit `.js`-Endung (NodeNext-Modul-Resolution), auch
  wenn die Quelldatei `.ts` ist.
- `package.json`-Version wird zur Laufzeit über `createRequire` in
  `src/index.ts` gelesen, nicht hardcodiert. Beim Ändern der Build-Config
  darauf achten, dass `../package.json` von `dist/index.js` aus relativ zu
  `dist/` weiterhin auffindbar bleibt.
- Vor jedem Release wird mit SkillSpector gescannt, Ergebnis landet in
  `SECURITY.md`.
- `src/index.ts` braucht ein manuelles Shebang (`#!/usr/bin/env node`), `tsc`
  fügt keins hinzu. Fehlt es, brechen `npx` und der `bin`-Symlink mit
  "import: command not found" ab.
- Runtime-Deps sind auf exakte Versionen gepinnt (kein `^`). `zod` bewusst auf
  die Version gepinnt, die `@modelcontextprotocol/sdk` selbst mitbringt, sonst
  gibt es eine doppelte Zod-Instanz und TypeScript explodiert bei der
  Typ-Instanziierung. Beim Bumpen von `@modelcontextprotocol/sdk` die
  zod-Version des SDKs prüfen und mitziehen.
- Release-Publish läuft zweistufig über npm Trusted Publishing: CI macht nur
  `npm stage publish --provenance` (staged, geht nicht live), ein Maintainer
  mit 2FA gibt danach per Hand `npm stage approve <id>` frei. Direktes
  `npm publish --provenance` aus CI schlägt mit 404 fehl, weil die Trusted-
  Publisher-Verbindung das absichtlich nicht erlaubt.
- Zusätzlich zum npm-Publish gibt es `server.json` für die offizielle MCP
  Registry (registry.modelcontextprotocol.io), veröffentlicht über
  `mcp-publisher` unter `io.github.brodesigns/`. `server.json`s `version` und
  das `version` im dortigen npm-`packages`-Eintrag müssen manuell synchron zu
  `package.json`s `version` und `mcpName` gehalten werden, das ist nicht
  automatisiert. Bei jedem Versionsbump also `server.json` mitziehen.
