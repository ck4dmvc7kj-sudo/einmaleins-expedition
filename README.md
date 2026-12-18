# Einmaleins-Expedition

Ein spielerischer Rechentrainer für das 1×1. Man fliegt mit einer Rakete von Planet zu Planet:

1. **Einmaleins-Nebel:** Reihen 1/2/5/10, 3–4, 6–7, 8–9, gemischt, Lückenaufgaben
2. **Geteilt-Galaxie:** Geteilt durch 2–10, Mal und geteilt gemischt
3. **Nullen-System:** 7 · 30, 40 · 60, 800 · 30, 2400 : 30
4. **Punkt-vor-Strich-Haufen:** 3 · 4 + 5, 36 : 4 + 7, 3 · 4 + 5 · 6
5. **Meister-Station:** Meisterprüfung mit allem gemischt

Dazu gibt es Sterne, XP, Ränge, Abzeichen, eine 60-Sekunden-Blitzrunde, eine farbige 1×1-Tafel mit Reparatur-Mission, einen Hangar zum Freischalten und ein Warm-up beim Öffnen.

## Spielstand

Der Fortschritt wird im Browser des jeweiligen Geräts gespeichert. Mit «Spielstand speichern» lässt er sich als JSON-Datei sichern und auf einem anderen Gerät mit «Spielstand laden» wieder einlesen.

## Neue Levels

Die ganze App steckt in `index.html`. Ein neues Level ist ein Eintrag in der Liste `LEVELS` (siehe Kommentar im Code). Die `id` eines Levels nie ändern, sonst gehen die gespeicherten Sterne verloren.
