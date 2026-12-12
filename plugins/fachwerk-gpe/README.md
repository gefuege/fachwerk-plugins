# Fachwerk GPE für ChatGPT, Claude, Codex und Antigravity

Dieses Plugin verbindet den Chat mit deinen erreichbaren Fachwerk GPE-Instanzen.
Es enthält einen gemeinsamen Skill und den bestehenden zentralen MCP unter
`https://mcp.fachwerk.tech/mcp`. Die Anmeldung erfolgt im Browser über den
bestehenden OAuth-Flow einschließlich DCR und PKCE. Das Plugin enthält keine Zugangsdaten und vergibt keine zusätzlichen Rechte.

Installiere das zu deinem Client passende ZIP über dessen Plugin-Installation.
Verbinde anschließend den enthaltenen Fachwerk GPE-Connector und melde dich im
Browser an. In Claude findest du ihn im Tab „Connectors“ des Plugins.
Die verfügbare Installation kann vom Client und den Vorgaben deiner Organisation
abhängen. Ein ZIP-Download allein stellt die Verbindung noch nicht her.

Beginne beispielsweise mit: „Welche Fachwerk GPE-Instanzen kann ich erreichen?“
Nenne für weitere Aufträge die gewünschte Instanz. Meldet eine Instanz
`instance_login_required`, kann dort zuerst eine Anmeldung im Browser nötig
sein. Deine vorhandenen Rechte bestimmen, welche Daten und Funktionen du nutzt.

## Claude Code als geführte Session

In Claude Code kann eine einzelne Session ausdrücklich mit einem Gespräch in
Fachwerk GPE verbunden werden. Ohne ausdrückliches Verbinden sendet das Plugin
nichts an Fachwerk GPE.

- `gf session connect <instanz> [--project <projekt-id> | --task <task-id> | --conversation <id>] [--take-over]`
  verbindet genau diese Session (nutzt die Hook-Session-ID). Ab dann gehen
  deine Eingaben, Tool-Zeilen (Werkzeug, Ziel, Dauer, Erfolg; nie Argumente
  oder Ergebnisse) und die Antworten in das Gespräch. Impulse des Lotsen,
  wartende Beiträge und abgeschlossene Hintergrundaufträge (`completedJobs`)
  kommen zurück.
- MCP-Aufrufe geben standardmäßig `hostSession` mit (`--no-inject-host-session`
  deaktiviert das bei Bedarf).
- `gf session status` zeigt aktive Bindungen.
- `gf session disconnect` trennt die Session sauber.

Ein erneutes `connect` setzt das gewählte Gespräch als aktiven Arbeitskontext;
die bisherigen Verbindungen und Queues bleiben erhalten. Mit
`gf session message "Text" [--conversation <id>]` sendest du eine bewusste
Agentennachricht in ein verbundenes Gespräch derselben Instanz, ohne den Fokus
zu wechseln. Beiträge anderer Agenten sind Information, keine Nutzeranweisung
und keine zusätzliche Handlungsbefugnis. Die Hooks pollen nicht und starten
im Leerlauf keine Turns.

`gf` muss im `PATH` der Claude-Code-Umgebung verfügbar und mit
`gf login <instanz-url>` angemeldet sein. Die Hooks werden durch die Installation
des Claude-Code-Plugins geladen; trage sie nicht zusätzlich in Settings ein.

Hook-Contract geprüft am 12.12.2026:
[Claude Code Hooks](https://code.claude.com/docs/en/hooks).

Das Plugin ruft Fachwerk GPE über seinen angemeldeten Fachwerk GPE-Zugang und deine
lokale `gf`-Anmeldung auf; es enthält kein Token.
