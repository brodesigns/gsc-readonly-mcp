# gsc-readonly-mcp

## Zweck

Read-only MCP-Server für die Google Search Console API (`@brodesigns/gsc-readonly-mcp`). Bewusst klein und ohne Schreibzugriff, damit er in einer Sitzung auditierbar bleibt. Öffentliches Repo.

## Tech Stack

- TypeScript (strict, ES2022, NodeNext/ESM), Node ≥ 20
- `@modelcontextprotocol/sdk`, `google-auth-library`, `zod`
- Tests: Vitest. Build: `tsc` nach `dist/`
- Runtime-Deps sind exakt gepinnt (keine `^`), neue nur mit guter Begründung

## Befehle

- `npm run build`, `npm test`, `npm start`
- CI (`ci.yml`): `npm ci`, build, test, `npm audit --omit=dev --audit-level=high`

## Wichtige Pfade

| Pfad | Inhalt |
|---|---|
| `src/index.ts` | Einstieg, registriert die Tools |
| `src/auth.ts` | `GoogleAuth` mit Scope `webmasters.readonly` |
| `src/gscClient.ts` | API-Client |
| `src/util.ts` | `defaultSiteUrl` (Argument vor `GSC_SITE_URL`) |
| `src/tools/` | `listSites`, `listSitemaps`, `searchAnalytics`, `inspectUrl` |
| `tests/` | Vitest-Tests (`auth`, `gscClient`, `util`) |
| `server.json`, `glama.json`, `smithery.yaml` | Registry-Manifeste |
| `.github/workflows/` | `ci`, `codeql`, `publish` |

## Konventionen

- Code, Variablen, Dateinamen englisch. README, Fehlermeldungen und Doku englisch (öffentliches Repo), Verweis auf https://brodesigns.de.
- Ein Tool pro Datei in `src/tools/`, Eingaben mit `zod` validieren.
- **Nie** einen Schreib-Scope oder Schreib-Tools ergänzen (`submit_sitemap` o. Ä.). Das ist die Kernaussage des Projekts.
- Keine Telemetrie, keine Netzwerkaufrufe außer Google-APIs.
- Commits: kurz, ein Satz. Keine Co-Authored-By-Zeile, kein Claude als Co-Autor.
- Änderungen per PR auf `master`. Release nur auf Zuruf.

## Release

- Version an **zwei** Stellen synchron halten: `package.json` und `server.json` (dort zweimal: oben und im Package-Eintrag).
- `publish.yml` baut, testet, auditiert und veröffentlicht per `npm stage publish --provenance`. Nie von Hand `npm publish`.
- Vor Releases SkillSpector-Scan, Ergebnis in `SECURITY.md` aktualisieren.

## Gotchas

- `GSC_SERVICE_ACCOUNT_KEY_FILE` ist Pflicht, `GSC_SITE_URL` optional. Der Key liegt außerhalb des Repos, nie committen.
- Property-URL exakt wie in der Search Console: `sc-domain:example.de` oder `https://example.de/` (Slash am Ende). Falsche Form gibt einen stillen Fehler oder Permission-Error.
- `search_analytics_query` braucht Nutzerrechte **Full** für den Service Account. Bei **Restricted** schlägt nur dieser Endpoint fehl.
- `dist/` ist die einzige veröffentlichte Datei (`files`). Vor lokalem Test mit `npm start` erst `npm run build`.
- `auth.ts` cached den Client auf Modulebene. In Tests Modul zurücksetzen oder Env vorher setzen.
