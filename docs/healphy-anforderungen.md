# Healphy – Anforderungsliste (Case Study, Prototyp, Portfolio)

Stand: 10.12.2026 (Export) · Übergabe an eine neue KI / Claude Code (Ziel: Astro → GitHub → Vercel, Domain bei Strato)

Legende: ✅ umgesetzt · 🧪 im Test · ⬜ offen · ❓ Entscheidung/Info von Lukas nötig

## Quellen der Wahrheit
- Design: Figma `dCE2nqqe6zSu9cghoY2NhJ` (Physio-App) – Hi-Fi-Seite 799:6377, Design System 1:14171, aktuelles Dashboard 799:6826, Abschluss-Set 275:4630. Figma gewinnt; bei Screen-Override vs. Design-System-Komponente gilt nach Rückfrage das Design System.
- Umsetzung: `index.html` (Case Study) und `prototyp.html` (klickbarer Prototyp) in diesem Export; Originalquellen in `canvas-source/`.
- Daten: `data/Physiotherapie_Umfrage.csv` (n = 21) → ausgewertet in `docs/healphy-umfrage-zahlen.md` (verbindlich).
- Weitere Inhalte bei Lukas: Notion (Interviews P1–P4, Insights-Seite, Desk Study), Miro-Board „Lukas Vogt – Portfolio Projekt – PD 08/26“, Präsentation HealPhy_Praesentation.pdf.

---

## 1. Global
- ✅ Deutsch, Schrift Figtree 400/500/600/700 (Google Fonts), auch in Tooltips/Buttons explizit setzen.
- ✅ Seitenhintergrund #FAFAF7, Text #111827.
- ✅ Gestaltungsprinzip „ruhig“: wenige Karten, Inhalte frei mit feinen Linien (#E7E5DC); Karten, wenn nötig, im **Glas-Design**.
- ✅ Palette (aus Double Diamond): Problem #FBD3C1, Erkenntnis #F7E8A4, Lösung #CBEBDF → #C6E2F6; Akzent Orange-Rot #F4693C; Pain-Point-Punkt #DC4A26; Datenkreise kräftiger: Routine #FBD3C1→#F4A07E, Zeit #F7E8A4→#EDC94C, 15 Min #B9E3D4→#8EC3EC.
- ✅ Glas-Karte (Muster): rgba(255,255,255,.52), backdrop-filter blur(14px) saturate(1.3), Rand 1px rgba(255,255,255,.75), inset Lichtkante, weicher Schatten; dahinter 2–3 verschwommene Farbflecken (blur ~40px, Deckkraft .3–.42). Fallback bei prefers-reduced-transparency: weiß.
- ✅ Zielgerät „ein Block = ein Screen“: 15″-Laptop (1536 × 864, ~730 px sichtbar).
- ✅ Entscheidungs-Blöcke heißen nur „Entscheidung“ (ohne Nummer) + Themen-Pille.
- ✅ Begriffs-Tooltip (Muster): gepunktet unterstrichen, Hover/Fokus/Tap zeigt dunklen Tooltip; reines CSS.
- ✅ Kopfzeile sticky, zweiteilig: obere Zeile „← Alle Projekte / Healphy · Case Study“ blendet beim Runterscrollen per transform aus, beim Hochscrollen ein; Kapitelleiste 00–05 bleibt (aktives Kapitel fett, mobil horizontal scrollbar). Halbtransparent mit Blur.
- ✅ prefers-reduced-motion überall respektiert.
- ✅ Icons: Schritt „Interviews“ = Sprechblase mit Pegelstrichen; vor „Stimmen aus den Interviews“ = Schallwelle (7 Balken, Inline-SVG, Stroke 1,5).
- ⬜ Kontakt/Footer.

## 2. Case Study – Kapitel
- ✅ **00 Intro / Hero:** Eyebrow, „Healphy“, Unterzeile „Physioübungen, die in den Alltag passen.“, Kurztext (62 %), Rolle/Zeitraum/Tools/Methoden, Button „Prototyp in Figma ansehen“. Rechts drei Screens frei (keine Karte). Hintergrund über volle Breite: links Gelb (bis weit nach unten, mit dezentem Orange-Rot-Hauch), rechts Mint→Blau.
- 🧪 **Auf einen Blick + Double Diamond** als dunkler Block (#111827), zurücknehmbar. Drei Spalten Problem/Erkenntnis/Lösung ohne Kästen. Double Diamond ohne Knotenpunkte/Eyebrows, Outcome-Spalte grau, Pille „→ Wirkt das Produkt?“ (❓ Formulierung).
- ✅ **01 Problem:** 62 % zählt hoch; Satz mit Umbruch „… verordneten Übungen / nur teilweise oder gar nicht.“
- ✅ **02 Discovery:**
  - Überschrift „Was Menschen wirklich vom Üben abhält.“ (einzeilig ab ~1280 px), KI-Kreis rechts.
  - Vorgehen in 3 Schritten ohne Karten; „Stimmen aus den Interviews“ (Icon vor Überschrift, 3 Spalten ohne Karten).
  - **Entscheidung · Zielgruppe „Primäre Zielgruppe: Alltagsgestresste.“:** oben Glas-Karte „Aus der Umfrage“ (n = 21) mit Frage F9 + Kreisen 52 % Keine festen Routinen / 38 % Alltag, Job, Familie ließen keine Zeit; rechts F12 mit 71 % Höchstens 15 Minuten (Kreise animiert). Darunter (24 px eingerückt): Pain Points (weiße Chips, roter Punkt) → Primäre Zielgruppe (dunkle Chips) | Warum: „Nicht nur die Angaben aus der Umfrage haben zu dieser Entscheidung beigetragen.“ + Skalierbarkeit (2 Sätze von Lukas, „Schmerzgetriggerte“ mit Tooltip ❓ Definition bestätigen).
  - Persona Laura.
  - **Entscheidung „Gamification? Erst einmal nicht.“** (Pille „Hypothese relativiert“): Hypothese frei mit Pille „Nur teilweise bestätigt“; „Was die Daten zeigten“: Glas-Karten – Umfrage 71 % langweilig vs. 29 % als Grund (animiert), Desk Research Hamari et al. 2014 / Deci et al. 1999 mit Links; Entscheidung frei: „Langeweile ist real, aber nicht der Hauptgrund.“ + Text Variante B (Lukas).
  - **Ergebnis des Problemraums:** H3 „Vom Problem- in den Lösungsraum.“ + Text von Lukas; Problem Statement (Label links, rechts Tags Laura · Fehlende Routine · Wenig Zeit über dem Statement „Laura braucht eine verlässliche Möglichkeit, ihre Übungen im Alltag unterzubringen, weil sie es bisher nicht schafft, diese zu integrieren.“); **HMW** „Wie könnten wir es Laura erleichtern, ihre Übungen zu machen, sodass Aufwand und Widerstand für sie gering genug sind?“ groß, startet 40 px unter dem Statement, wird beim Scrollen mittig fixiert (sticky) und füllt sich Wort für Wort (blass → Mint → Blau → Schwarz); erst danach erscheint Ideation.
- ✅ **03 Ideation:** Einleitung (Landscape Scan → Brainstorming → Idea Napkins …); **Idea Napkin** als eine Glaskarte (Farbflecken dahinter dezent: Rot / Orange / Salbeigrün): Kopf mit Titel + Importance/Effort/Impact, drei freie Spalten Problem & Need → Lösung (Was/Wie/Wann) → Mehrwert, unten Hypothese. User Flow.
- ✅ **04 Prototyping & Testing**, KI-Kreis auf Höhe „Testen, verstehen, umbauen.“
- ✅ **Final Design** S1–S5 interaktiv; **05 Outcome** („Daten vor Bauchgefühl“: Langeweile erwies sich als Nebengrund).

## 3. KI-Hinweise („Wie habe ich hier KI genutzt?“)
- ✅ Runder Auslöser (56 px, Sparkle, drehender Regenbogenring + Puls) rechts auf Höhe der Kapitelüberschrift (Discovery, Prototyping). Öffnet als Container Transform zur Karte (nach links 28 px über Inhaltsbreite), Scrim, schließt per Icon/Esc/Klick außerhalb/Scroll.
- ✅ Karte Discovery „Interviews schneller auswerten“ (2–3 Tage vs. ~2 Std., 4 Schritte Ich/Claude). Karte Prototyping „Von der gesprochenen Idee zum Frame“.
- ❓ Anonymisierung der Transkripte bestätigen. ⬜ dritte Stelle Usability-Tests.
- ❗ Keine Markenlogos (kein Claude-Logo), nur neutrales Sparkle.

## 4. Klickbarer Prototyp (`prototyp.html`)
- ✅ Etappe 1 Dashboard (5/10/15, Einheit ansehen mit Shared Element, Wochenziel „Pegel“), Etappe 2 Übung/Pause/Übergang, Dialog „Einheit beenden“. Demo-Tempo 8/10/5 s, Echtzeit 45/30/10 s (data-speed).
- ⬜ Etappe 3 Abschluss, Etappe 4 Fortschritt/Profil/Videoanleitung, Einbau als Sektion „Prototyp ausprobieren“ mit Tempo-Schalter.
- ❓ Anleitungstexte für 5 Übungen, Brustdehnung bei 10 Min, Figuren in 2x.

## 5. Technik für die Website-Umsetzung
- Die `.dc.html`-Dateien stammen aus Claude Design (eigene Runtime). `index.html`/`prototyp.html` laufen standalone im Browser (kleiner DCLogic-Shim, Event-Bindung über data-h-*). Für Astro: Markup + CSS übernehmen, JS-Klasse `Component` als Client-Script/Island.
- Animationen sind imperativ (requestAnimationFrame, data-Attribute): data-hp-countup, data-hp-grow, data-hp-ring (SVG-Kreis), data-hp-countgroup; HMW-Fill `paintHmw()` mit `[data-hp-hmw-stage]` (setzt --hmw-top/--hmw-h auf <html>); Kopfzeile `data-tb-hidden`.
- Kopfzeile nie über Höhe einklappen (Scroll-Anchoring-Flackern) – nur transform.
- Assets lokal in `assets/` (Dateiname = alte Blob-ID).
- Altlasten im CSS (ungenutzt): .hp-aff-*, .hp-voice-ic, .hp-dd-dot/-end, .hp-zg-*/.hp-zg2–6-*, .hp-gl-*.
