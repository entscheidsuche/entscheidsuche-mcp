# entscheidsuche-mcp in Clients einbinden

Der Server ist erreichbar unter

```
https://mcp.entscheidsuche.ch/mcp
```

Transport: **Streamable HTTP** (Model Context Protocol, JSON-RPC 2.0 über
`POST` mit optionalem SSE-Streaming für Server-Push). Es ist keine
Authentifizierung nötig — ein Konto ist nicht erforderlich, der Server
ist öffentlich.

> **Stand und Vorbehalt:** Die hier beschriebenen Schritte sind nicht in
> jedem aufgeführten Client praktisch durchgespielt — sie beruhen teils
> auf den offiziellen Dokumentationen der jeweiligen Anbieter. MCP ist
> ein junges Protokoll, und Anbieter ändern Konfigurations-Pfade,
> Tarif-Einteilungen, Tool-Namen und Discovery-Mechanismen regelmässig
> und manchmal kurzfristig. Bei Abweichungen zur offiziellen Doku gilt
> die offizielle Doku — Verweise auf die jeweiligen Hilfeseiten stehen
> am Ende des entsprechenden Abschnitts. Bitte Rückmeldung geben, wenn
> ein Schritt nicht mehr passt.

## Übersicht

| Client | Frontend / Service | MCP-Anbindung | Subscription für MCP |
| --- | --- | --- | --- |
| [Claude (Web, Desktop, Mobile)](#claude-web-desktop-und-mobile-app) | claude.ai, Desktop-App, iOS/Android | Connectors-Verzeichnis | alle Tarife, auch Free |
| [Claude Desktop, lokal](#claude-desktop-lokale-konfiguration-ausweichlösung) | macOS-/Windows-App | JSON-Config (stdio über Bridge), nur Ausweichlösung | gratis |
| [Claude Code](#claude-code-cli) | Terminal | Konto-Connectors oder `claude mcp add` (HTTP nativ) | Pro / Max / Team / Enterprise oder API-Credits |
| [Claude API](#claude-api-direkt) | Eigener Code | `mcp_servers` + `mcp_toolset` (Beta) | API-Konto (pay-as-you-go) |
| [ChatGPT](#chatgpt) | chatgpt.com, Desktop | Plugins → «Add custom MCP server» | ChatGPT Plus / Pro / Business / Enterprise / Edu |
| [Perplexity](#perplexity) | perplexity.ai, Desktop, Mobile | Connectors (MCP) | Perplexity Pro / Enterprise (sich entwickelnd) |
| [VS Code + Copilot](#vs-code-mit-github-copilot) | VS Code | `.vscode/mcp.json` | GitHub Copilot Pro o.ä. |
| [Cursor](#cursor) | Cursor-Editor | UI oder `~/.cursor/mcp.json` | gratis und kostenpflichtig |
| [Cline / Continue.dev / Zed](#weitere-open-source-clients) | VS Code / Editor | Editor-spezifische Config | Open Source / gratis |
| [MCP Inspector](#mcp-inspector-zum-testen) | Browser-Tool | URL eingeben | gratis |

---

## Claude (Web, Desktop und mobile App)

entscheidsuche.ch ist seit Dezember 2026 im
[Connectors-Verzeichnis](https://claude.com/connectors) von Anthropic
gelistet. Verzeichnis-Connectors stehen in allen Tarifen zur Verfügung,
auch im Free-Tarif. Einmal verbunden, ist der Connector im Web, in der
Desktop-App, in den mobilen Apps und in Claude Code verfügbar.

1. [claude.ai/customize/connectors](https://claude.ai/customize/connectors)
   öffnen (**Customize → Connectors**; in der Desktop-App **Customize** in
   der Seitenleiste, dann **Connectors**).
2. *„Discover"* wählen, im Suchfeld `entscheidsuche` eingeben und den
   Eintrag *entscheidsuche.ch – Swiss Court Decisions* öffnen.
3. *„Connect to Claude"* wählen. Eine Anmeldung ist nicht nötig; der
   Connector ist sofort verbunden.
4. Im Chat über **+** → *Connectors* prüfen, dass entscheidsuche.ch
   eingeschaltet ist. Vor dem ersten Tool-Aufruf kann Claude um Freigabe
   bitten (*„Allow once"* oder *„Always allow"*). Unter
   **Customize → Connectors** → entscheidsuche.ch → *Tool permissions*
   lässt sich das dauerhaft einstellen.

Die Tools `search`, `semantic_search`, `keyword_search`,
`search_by_case_number`, `fetch_document`, `fetch`, `list_hierarchy`,
`list_facets` und `server_info` erscheinen anschliessend auf der Seite
des Connectors.

> **Team und Enterprise:** Ein Owner fügt den Connector für die
> Organisation hinzu (*„Connect for your team"*, alternativ unter
> **Organization settings → Connectors**). Mitglieder ohne diese
> Berechtigung sehen stattdessen *„Request"* und können den Connector
> damit beim Owner anfragen.
>
> Doku: <https://claude.com/docs/connectors/getting-started> ·
> <https://claude.com/docs/connectors/directory>

---

## Claude Desktop, lokale Konfiguration (Ausweichlösung)

In der Regel nicht nötig: Die Desktop-App verwendet dieselben Connectors
wie das Claude-Konto (siehe oben). Die lokale Konfiguration über
`claude_desktop_config.json` ist nur noch eine Ausweichlösung, wenn der
Weg über das Konto nicht zur Verfügung steht. Der Pfad:

- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

Lokal konfigurierte Server spricht die Desktop-App über **stdio** an.
Für unseren HTTP-Server gibt es die kleine Bridge `mcp-remote`, die per
`npx` ausgeführt wird:

```jsonc
{
  "mcpServers": {
    "entscheidsuche": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://mcp.entscheidsuche.ch/mcp"]
    }
  }
}
```

Voraussetzung: Node.js 18+ ist installiert (für `npx`). Nach dem
Speichern Claude Desktop einmal komplett beenden und neu starten.

> Doku: <https://modelcontextprotocol.io/docs/develop/connect-local-servers> ·
> `mcp-remote`: <https://www.npmjs.com/package/mcp-remote>

---

## Claude Code (CLI)

Wer in Claude Code mit dem Claude-Konto angemeldet ist, hat die auf
claude.ai verbundenen Connectors automatisch zur Verfügung, also auch
entscheidsuche.ch aus dem Verzeichnis. Sonst (z. B. bei Anmeldung mit
API-Schlüssel) den Server direkt hinzufügen; Claude Code unterstützt
Streamable HTTP nativ:

```bash
claude mcp add --transport http entscheidsuche https://mcp.entscheidsuche.ch/mcp
```

Status prüfen mit `claude mcp list`, entfernen mit
`claude mcp remove entscheidsuche`.

> **Voraussetzung:** Claude Code und ein Claude-Konto mit Pro-, Max-,
> Team- oder Enterprise-Plan oder ein Anthropic-API-Konto mit Credits.
>
> Doku: <https://code.claude.com/docs/en/mcp>

---

## Claude API (direkt)

Wer eigene Anwendungen baut, kann den Server über den MCP-Connector der
Messages API einbinden, ohne lokal etwas zu installieren. Der Server
wird in `mcp_servers` deklariert, seine Tools werden mit einem
`mcp_toolset` in `tools` freigeschaltet:

```python
import anthropic

client = anthropic.Anthropic()
resp = client.beta.messages.create(
    model="claude-sonnet-5-5",
    max_tokens=2048,
    mcp_servers=[
        {
            "type": "url",
            "url": "https://mcp.entscheidsuche.ch/mcp",
            "name": "entscheidsuche",
        }
    ],
    tools=[{"type": "mcp_toolset", "mcp_server_name": "entscheidsuche"}],
    messages=[{"role": "user", "content": "Suche Bundesgerichtsentscheide zu BGE 142 III 1."}],
    betas=["mcp-client-2025-11-20"],
)
print(resp.content)
```

> **Voraussetzung:** Anthropic-API-Konto mit Pay-as-you-go-Credits.
> Der MCP-Connector ist eine Beta-Funktion (Header
> `mcp-client-2025-11-20`; der frühere Header `mcp-client-2025-04-04`
> ist abgekündigt). Name und Format können sich ändern, daher Doku
> konsultieren.
>
> Doku: <https://platform.claude.com/docs/en/agents-and-tools/mcp-connector>

---

## ChatGPT

In ChatGPT wird ein eigener MCP-Server als **Plugin** angelegt (Stand
November 2026; frühere Anleitungen nennen «Settings → Connectors» und einen
Developer Mode, beides ist dafür nicht mehr nötig).

1. Im Browser <https://chatgpt.com/plugins> öffnen (oder in der Seitenleiste
   **Plugins** wählen).
2. Auf dieser Seite den **Plus-Button** wählen, dann *„Add custom MCP
   server"*. Gemeint ist nicht das Plus im Eingabefeld des Chats.
3. **Name:** `entscheidsuche.ch`; unter *Connection* die URL
   `https://mcp.entscheidsuche.ch/mcp`; Authentifizierung: *No
   authentication*.
4. Den Warnhinweis mit *„I understand and want to continue"* bestätigen,
   *„Create as a plugin"* wählen und das Plugin installieren.
5. Neue Unterhaltung beginnen, im Eingabefeld `@` tippen und
   *entscheidsuche.ch* auswählen — oder den Dienst im Prompt nennen
   («Nutze entscheidsuche.ch …»).

> **Voraussetzung:** ChatGPT Plus, Pro, Business, Enterprise oder Edu.
> Erprobt ist die Einrichtung mit einem Plus-Konto. In Business-, Enterprise-
> und Edu-Workspaces dürfen nur Admins bzw. Owner Plugins anlegen.
>
> **Hinweise:**
> - Das Plugin ist auch in der Desktop-App verfügbar, sobald es angelegt ist.
> - ChatGPT speichert die Tool-Liste. Nach einer Änderung am Server auf der
>   Plugins-Seite *„Refresh"* wählen und eine neue Unterhaltung beginnen.
> - Welche Abfragen ChatGPT absetzt, zeigt die Oberfläche nicht im Einzelnen
>   an; die Zeile «nachgedacht» über der Antwort enthält nur den Gedankengang
>   und allfällige Websuchen.
> - Wie viele Volltexte ChatGPT liest, hängt vom eingestellten Denkaufwand
>   ab. Für Recherchen einen hohen Denkaufwand wählen und im Prompt
>   ausdrücklich verlangen, dass die Entscheide im Volltext gelesen werden.
> - Der Server stellt die Tools `search` und `fetch` bereit, die OpenAI für
>   Deep Research vorsieht. Praktisch erprobt ist das Zusammenspiel mit Deep
>   Research nicht.
>
> Doku: <https://developers.openai.com/api/docs/guides/custom-mcp-server>

Beispiel-Prompts stehen auf <https://mcp.entscheidsuche.ch> unter
«Typische Anwendungsfälle».

---

## Perplexity

Perplexity hat im Lauf von 2025 begonnen, Custom-Connectors über MCP
einzubinden. Die UI-Pfade haben sich mehrfach geändert; Stand 2025/2026
führt der Weg in der Regel über die Connectors-Verwaltung im
Settings-Bereich (für individuelle Konten) oder über die
Workspace-Administration (für Enterprise/Business).

1. perplexity.ai → **Settings** → **Connectors** *(bzw. „Integrations"
   bzw. im Enterprise-Workspace „Workspace settings → Connectors")*.
2. *„Add custom connector"* / *„Add MCP server"* wählen.
3. Eintragen:
   - Name: `entscheidsuche`
   - Server URL: `https://mcp.entscheidsuche.ch/mcp`
   - Authentication: *None*
   - Transport (falls abfragbar): *Streamable HTTP*.
4. Connector im Chat aktivieren (Tools-/Connectors-Symbol unter dem
   Eingabefeld).

> **Voraussetzung:** Custom-MCP-Connectors sind in den kostenpflichtigen
> Tarifen vorgesehen — typischerweise Perplexity Pro, Enterprise oder
> Business; im Free-Tier ist die Funktion regelmässig nicht verfügbar
> oder eingeschränkt. Stand und Verfügbarkeit ändern sich in Perplexity
> öfter als bei den anderen Anbietern; dieser Eintrag wurde nicht
> selbst durchgespielt.
>
> Doku: <https://www.perplexity.ai/help-center>

---

## VS Code mit GitHub Copilot

Copilot Chat (Agent-Mode) liest MCP-Konfigurationen aus
`.vscode/mcp.json` im Workspace **oder** aus der Settings-UI:

```jsonc
// .vscode/mcp.json
{
  "servers": {
    "entscheidsuche": {
      "type": "http",
      "url": "https://mcp.entscheidsuche.ch/mcp"
    }
  }
}
```

Aktivieren über *Command Palette → „MCP: Add Server"* oder durch direktes
Editieren der Datei. Im Chat dann *„Agent"*-Modus wählen, das
Werkzeug-Symbol klicken und die Tools aktivieren.

> **Voraussetzung:** GitHub Copilot Pro, Pro+, Business oder Enterprise.
>
> Doku: <https://code.visualstudio.com/docs/copilot/customization/mcp-servers>

---

## Cursor

Cursor (KI-Code-Editor, Fork von VS Code) unterstützt MCP über
`~/.cursor/mcp.json`:

```jsonc
{
  "mcpServers": {
    "entscheidsuche": {
      "url": "https://mcp.entscheidsuche.ch/mcp"
    }
  }
}
```

Alternativ über die UI: **Settings → MCP → Add new MCP server**.

> **Voraussetzung:** Cursor (gratis Tier verfügbar; bezahlte Pläne für
> erweiterte KI-Features). MCP-Funktionalität ist in allen Tiers
> enthalten.
>
> Doku: <https://docs.cursor.com/context/model-context-protocol>

---

## Weitere Open-Source-Clients

Diese Clients sprechen den Server gleichermassen an — mit kleinen
Konfigurations-Unterschieden:

- **Cline** (VS Code Extension, Open Source): `cline_mcp_settings.json`
  mit demselben Schema wie Cursor.
- **Continue.dev** (VS Code Extension): `~/.continue/config.json` →
  `mcpServers`-Block analog.
- **Zed** (Editor): `Settings → Tools → MCP Servers` → URL eintragen.
- **5ire**, **goose**, **LibreChat**, **Open WebUI**, **LobeChat**:
  jeweils ein „Custom MCP server"-Eintrag mit der URL oben.

> **Subscription:** Editor-/Frontend-Lizenz nach Wahl, MCP-Anbindung
> grundsätzlich kostenlos. Was kostet, ist das Sprachmodell, das hinten
> dran hängt — wer einen lokalen Llama, Qwen o.ä. nutzt, kommt komplett
> ohne kommerzielles Abo aus.

---

## MCP Inspector (zum Testen)

Vor jeder produktiven Einbindung lohnt ein kurzer Smoke-Test mit dem
offiziellen Inspector:

```bash
npx @modelcontextprotocol/inspector
```

Im Browser-UI:

- Transport: **HTTP / Streamable HTTP**
- Server-URL: `https://mcp.entscheidsuche.ch/mcp`
- Auth: leer

Damit lassen sich Tool-Listen, Schemas und einzelne Aufrufe ohne
Subscription oder Account ausprobieren — ideal als Erstkontakt und für
Debugging.

> **Voraussetzung:** Node.js 18+. Komplett gratis und Open Source.
>
> Doku: <https://github.com/modelcontextprotocol/inspector>

---

## Hinweise zu Datenschutz und Lizenz

- Der MCP-Server protokolliert je Aufruf Zeitpunkt, IP-Adresse, anfragendes
  Programm, aufgerufene Funktion und Status, im Normalbetrieb jedoch nicht
  den Wortlaut der Suchanfragen. Die Protokolle werden nach spätestens drei
  Monaten gelöscht. Einzelheiten stehen in der
  [Datenschutzerklärung](https://entscheidsuche.ch/datenschutz).
- Was die jeweils gewählte LLM-Plattform mit den übermittelten Anfragen
  macht, regeln deren Nutzungsbedingungen — beim Einsatz in einem
  beruflich-juristischen Kontext sind insbesondere Berufsgeheimnis und
  DSGVO/DSG zu prüfen.
- Die Inhalte stammen aus [entscheidsuche.ch](https://entscheidsuche.ch);
  Lizenzbedingungen und Quellenangaben dort beachten.
