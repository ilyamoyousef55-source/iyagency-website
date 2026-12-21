# IY AGENCY Website: Regeln für KI-Assistenten

Diese Datei gilt für alle KIs, die hier mitarbeiten (Claude, ChatGPT/Codex).
Sie ist öffentlich. Keine internen Informationen eintragen.

## Projekt

- Website: https://iyagency.de (statisches HTML, CSS und JavaScript, kein Build-Schritt)
- Sprache der Website: Deutsch
- Startseite: `index.html`
- Leistungsseiten: je ein Ordner mit eigener `index.html`
  - `werbeagentur-guetersloh/`
  - `webdesign-guetersloh/`
  - `shopify-shop-erstellen-lassen/`
  - `app-entwickeln-lassen/`
  - `hochzeitsvideograf-guetersloh/`
  - `fotoshooting-guetersloh/`
- Medien: `videos/` (MP4 mit gleichnamigem JPG), `team/`, `fonts/`

## Design

- Hintergrund `#0A0A0A`, Akzent `#FF5B1F`; weitere Farben stehen im `:root` der jeweiligen Seite
- Schriften: Inter Tight, Instrument Serif, JetBrains Mono. Lokal aus `fonts/`, keine externen Font-Dienste
- Vorhandenen Stil weiterführen, keine neuen Farben oder Schriften ohne Freigabe

## Arbeitsregeln

1. Nur ändern, was die Aufgabe verlangt. Funktionierendes stehen lassen.
2. Änderungen auf einem eigenen Branch machen. `main` erst nach Freigabe durch Ilyamo ändern.
3. Nie zwei KIs gleichzeitig am selben Branch.
4. Preise, Leistungen, Kontaktdaten und Rechtstexte nur auf ausdrückliche Anweisung ändern.
5. Keine Bewertungen, Kunden, Zahlen oder Referenzen erfinden.
6. Keine Passwörter, API-Schlüssel, Kundendaten oder internen Pläne speichern.
7. `CNAME`, `.nojekyll` und die Schlüsseldatei `e4d6e8a9cda72439428771d7c90f4958.txt` nicht löschen oder umbenennen.
8. Neue Seite: Titel, Beschreibung, Canonical und strukturierte Daten ergänzen und in `sitemap.xml` eintragen.

## Prüfen vor der Übergabe

- Am Handy (ca. 390 px) und am Desktop (ca. 1440 px) ansehen
- Interne Links, WhatsApp-, E-Mail- und Telefon-Links testen
- Browser-Konsole ohne Fehler
- `prefers-reduced-motion` funktioniert weiterhin
- Kurz notieren, was geändert und was nicht getestet wurde

## Zusammenarbeit

- Claude setzt um, ChatGPT/Codex prüft und schlägt Verbesserungen vor.
- Beim Prüfen: Datei und Stelle nennen, Problem erklären, Lösung vorschlagen. Wichtigstes zuerst.
- Bei Widerspruch entscheidet Ilyamo.

## Aufgaben

Offene Aufgaben hier als `- [ ]` eintragen, erledigte als `- [x]` mit Datum.

- [ ] Erste Prüfung durch ChatGPT/Codex: alle Seiten auf Fehler, Ladezeit, Handy-Ansicht und Verständlichkeit prüfen
