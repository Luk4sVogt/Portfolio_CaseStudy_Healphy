# Healphy – Projektüberblick & Workflow (älterer Stand, ergänzend)

Figma: https://www.figma.com/design/dCE2nqqe6zSu9cghoY2NhJ/Physio-App (Hi-Fi-Seite 799:6377, Design System 1:14171, Mid-Fi 19:4930, Abschluss-Set 275:4630, Wochenziel-Set 275:4608, aktuelles Dashboard 799:6826)
Präsentation (Quelle für Testing & KPIs): HealPhy_Praesentation.pdf (Digitale Leute School, 6.11.2026)
Notion-Quellen: Interview-Übersicht P1–P4, Interview P1, Insights (Affinity/Empathy), Desk Study, Umfrage-Entwurf

## Prozess
- Research in bewusster Reihenfolge: Desk Research → Interviews (4) → Umfrage (Google Forms, n = 21)
- Synthese: Affinity Mapping, Empathy Mapping, Persona „Laura – Die Alltagsgestresste“ → Problem Statement → HMW
- Ideation (Landscape Scan, Brainstorming, Idea Napkins → Programmstufen 5/10/15 Min), Prototyping & Testing, Final Design, Outcome

## Workflow Figma → Umsetzung
Figma ist Single Source of Truth. Änderungen in Figma; „Sync <Screen>“ mit Link/node-id → Frame auslesen, Unterschiede nennen, nur diese übernehmen. Bei Abweichung Screen vs. Design-System-Komponente gilt nach Rückfrage das Design System (z. B. Primärbutton Medium 16).

## Prototyp-Entscheidungen
- Brustdehnung bei 10 Min nicht enthalten (Dashboard-Chips), obwohl Figma „Einstieg 10 Min“ sie zeigt.
- Übergangs-Untertitel: Phasenende „<Phase> abgeschlossen“, sonst „Übung k von N erledigt“.
- Zurück-Pfeil im Ablauf öffnet ebenfalls den Beenden-Dialog; nach der Pause startet der nächste Durchgang automatisch.
- Kein System-Feedback (Toast/Modal) beim Überspringen.

## Finale Umsetzung (geplant)
Claude Code → GitHub → Vercel, Domain bei Strato. Astro, Prototyp als Island. Danach Portfolio-Startseite, „Über mich“, zweite Case Study (Meal Planner).
