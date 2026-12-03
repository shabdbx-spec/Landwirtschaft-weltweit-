# Landwirtschaft weltweit – Geographie Q1

Eine mobiloptimierte, statische Lern-App für iPad, iPhone und Desktop. Die Inhalte orientieren sich am Arbeitsblatt **„Q1.1: AB2 – Thema: Landwirtschaft“**.

## Funktionen
- 30-Minuten-Lernpfad
- Sieben interaktive Raumbeispiele
- Fachbegriffe direkt im Text antippbar
- Vollständiges, durchsuchbares Glossar
- Vergleichsübersicht der sieben Schwerpunkte
- Fünf Fragen mit unmittelbarer Rückmeldung
- Lernfortschritt wird lokal im Browser gespeichert
- PWA-Unterstützung mit Offline-Cache

## Lokal starten
Einfach `index.html` im Browser öffnen. Für Service Worker und Installierbarkeit als PWA sollte die App über HTTPS oder einen lokalen Webserver laufen.

## Auf GitHub Pages veröffentlichen
1. Neues GitHub-Repository anlegen.
2. Alle Dateien und Ordner aus diesem Projekt hochladen.
3. In **Settings → Pages** als Quelle `Deploy from a branch` wählen.
4. Branch `main`, Ordner `/ (root)` auswählen und speichern.
5. Die angezeigte GitHub-Pages-Adresse auf dem iPad/iPhone öffnen.

## Auf iPad/iPhone installieren
1. Die veröffentlichte HTTPS-Seite in Safari öffnen.
2. Auf **Teilen** tippen.
3. **Zum Home-Bildschirm** wählen.
4. Den Namen bestätigen und hinzufügen.

## Inhalte und fachliche Genauigkeit
Das Arbeitsblatt liefert die sieben Raumbeispiele, ihre fachlichen Schwerpunkte und die fünf Untersuchungsdimensionen. Die App übernimmt diese Struktur. Die Glossardefinitionen sind ergänzende Lernhilfen; sie ersetzen keine Recherche zu den konkreten Fallbeispielen. Die App behauptet daher nicht, dass die Leitfragen bereits durch konkrete Länderfakten beantwortet sind.

## Anpassungen
- Raumbeispiele und Leitfragen: `app.js`, Array `cases`
- Fachbegriffe: `app.js`, Objekt `terms`
- Quiz: `app.js`, Array `quizQuestions`
- Farben und Layout: `styles.css`
