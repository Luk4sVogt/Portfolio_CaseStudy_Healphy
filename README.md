# Healphy – Case Study · Export für die Weiterarbeit

Stand: 10.12.2026 · Portfolio-Case-Study von Lukas Vogt (UX/UI), entstanden mit Claude (Claude Design Canvas).

## Was ist drin?
| Datei/Ordner | Inhalt |
|---|---|
| `index.html` | **Die komplette Case Study**, läuft offline im Browser (Doppelklick). Alle Animationen, KI-Karten, Scroll-Effekte funktionieren. |
| `prototyp.html` | Klickbarer App-Prototyp (Dashboard → Übung → Pause → Übergang). |
| `hero-split.html`, `hero-faecher.html` | Zwei ältere Hero-Varianten (nur als Referenz). |
| `assets/` | Alle Bilder (App-Screens, Übungsfiguren, Persona-Foto). Dateiname = alte Blob-ID. |
| `canvas-source/` | Originaldateien aus Claude Design (`*.dc.html`, `canvas.json`). Brauchen die Claude-Design-Runtime, also nur als Quelltext-Referenz. |
| `docs/healphy-anforderungen.md` | **Aktueller Stand aller Gestaltungs- und Inhaltsentscheidungen** – die wichtigste Datei für eine KI. |
| `docs/healphy-umfrage-zahlen.md` | Verbindliche, gegen die CSV geprüfte Umfragezahlen (n = 21). |
| `docs/healphy-aufgaben.md` | Offene Punkte, die Lukas selbst klären muss. |
| `docs/healphy-case-study-verlauf.md` | Älterer Projektüberblick (Workflow, Figma-Nodes). |
| `data/Physiotherapie_Umfrage.csv` | Rohdaten der Umfrage. |

## So geht es in einem neuen Chat weiter (Claude, ChatGPT o. a.)
1. Die ganze ZIP-Datei (oder mindestens `index.html`, `docs/` und `assets/`) hochladen.
2. Diesen Startprompt verwenden:

> Ich arbeite an meiner Portfolio-Case-Study „Healphy“ (Physio-App, UX/UI). Im Anhang ist der aktuelle Stand: `index.html` ist die fertige Seite, `docs/healphy-anforderungen.md` beschreibt alle Gestaltungsentscheidungen, `docs/healphy-umfrage-zahlen.md` die geprüften Zahlen (n = 21), `docs/healphy-aufgaben.md` die offenen Punkte. Bitte lies zuerst die Anforderungen und arbeite dann direkt in `index.html` weiter. Regeln: Deutsch, Schrift Figtree, ruhiges Design mit wenigen Karten (Karten im Glas-Design), Farben aus der Double-Diamond-Palette, keine erfundenen Zahlen oder Zitate, keine Markenlogos. Zeig mir Textvorschläge erst im Chat, bevor du sie einbaust.

3. Für die echte Website (Astro → GitHub → Vercel, Domain Strato): `index.html` als Vorlage geben; das JavaScript am Ende der Datei (Klasse `Component`) kann als Client-Script übernommen werden.

## Was außerhalb dieses Exports liegt (gehört Lukas, unabhängig vom Claude-Account)
- Figma-Datei „Physio-App“ (`dCE2nqqe6zSu9cghoY2NhJ`) – Design-Quelle.
- Notion: Interviews P1–P4, Insights-Seite, Umfrage-Entwurf, Desk Study.
- Miro-Board „Lukas Vogt – Portfolio Projekt – PD 08/26“.
- Präsentation HealPhy_Praesentation.pdf.

## Hinweise
- Google Fonts (Figtree) werden online geladen; offline fällt die Schrift auf eine Systemschrift zurück.
- Die Figma-Links in der Seite funktionieren nur, solange die Figma-Datei geteilt ist.
- Der Claude-Design-Link (claude.ai/artifact/…) ist nach dem Account-Wechsel nicht mehr erreichbar – dieser Export ersetzt ihn.
