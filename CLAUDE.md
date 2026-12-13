# Anweisungen für KI-Agenten

## Projekt
Bohnenpfad ist eine deutschsprachige Lern-Web-App: In kurzen Spiel-Lektionen wird man zum Kaffeekenner, ohne selbst Kaffee zubereiten zu müssen. Vorbild für Mechanik und Code ist die App „Kenner“ (Wein und Spirituosen), Kopie in `reference/kenner.html`.

## Lies zuerst
1. `docs/PLAN.md` – Ziel und Umfang
2. `docs/AUFGABEN.md` – was als Nächstes zu tun ist
3. `docs/LEKTIONEN.md` – Lektionen und Datenformat
4. `docs/WISSEN.md` – Fakten
5. `docs/DESIGN.md` – Aussehen

## Arbeitsweise
- Nimm die oberste offene Aufgabe aus `docs/AUFGABEN.md`. Eine Aufgabe pro Branch und Pull Request.
- Hake die Aufgabe erst ab, wenn alle Abnahmekriterien erfüllt sind.
- Prüfe jede Änderung im Browser bei 390 × 844 px, ohne Fehler in der Konsole.
- Fragen und offene Punkte unten in `docs/AUFGABEN.md` notieren statt raten.

## Feste Regeln
- Eine einzige `index.html` (HTML, CSS, JavaScript, Lektionen). Kein Framework, kein Build-Schritt, kein Server.
- Fortschritt nur in `localStorage`, immer in `try/catch`. Speicherschlüssel beginnen mit `bohnenpfad-`.
- `reference/` und `design/` nur lesen, nie ändern.
- Keine erfundenen Fakten. Was nicht in `docs/WISSEN.md` steht, erst mit Quelle belegen und dort ergänzen.
- Texte: Deutsch, du-Form, kurze normale Sätze, keine Werbesprache.
- Bedienbar per Tippen und Tastatur, Tippflächen mindestens 44 px, `prefers-reduced-motion` beachten.
- Selbst brühen ist nie Voraussetzung für eine Lektion.
