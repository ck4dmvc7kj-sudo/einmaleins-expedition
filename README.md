# Einmaleins-Expedition

Ein spielerischer Rechentrainer für das 1×1. Man fliegt mit einer Rakete von Planet zu Planet:

1. **Einmaleins-Nebel:** Reihen 1/2/5/10, 3–4, 6–7, 8–9, gemischt, Lückenaufgaben
2. **Geteilt-Galaxie:** Geteilt durch 2–10, Mal und geteilt gemischt
3. **Nullen-System:** 7 · 30, 40 · 60, 800 · 30, 2400 : 30
4. **Punkt-vor-Strich-Haufen:** 3 · 4 + 5, 36 : 4 + 7, 3 · 4 + 5 · 6
5. **Meister-Station:** Meisterprüfung mit allem gemischt
6. **Längen-Gürtel:** km, m, dm, cm, mm umrechnen, gemischte Schreibweise, rechnen (7 · 8 cm = 560 mm)
7. **Hohlmass-Wolke:** hl, l, dl, cl, ml
8. **Zeit-Strudel:** h, min, s, Tage, Wochen, Jahre, Bruchteile (¾ h) und Zeitspannen (8.40 bis 9.15 Uhr)
9. **Gewichts-Riesen:** t, kg, g, mg, dazu die Grössen-Prüfung mit allem gemischt

Die Welten 1–5 bilden die **Rechen-Galaxie**, die Welten 6–9 die **Grössen-Galaxie**. Nach bestandener Meisterprüfung gibt es einen Hyperraum-Sprung in die neue Galaxie; oben auf der Sternenkarte kann man zwischen den Galaxien wechseln. Ein neues Thema wird ein neuer Eintrag in `GALAXIES`.

Vom 24. bis 26. Dezember bringt ein Weihnachtsstern allen anderen Profilen einmal 30 Sternenstaub und das Abzeichen «Weihnachtsstern». Einstellungen in `XMAS` in der `index.html`.

Dazu gibt es Sterne, XP, Ränge, Abzeichen, eine 60-Sekunden-Blitzrunde, eine farbige 1×1-Tafel mit Reparatur-Mission, einen Hangar zum Freischalten und ein freiwilliges Warm-up (Karte unter dem Tagesziel).

**Belohnungen im Hangar:** Raketenfarben, Begleiter, Antriebe und Tastenfelder (das Tastenfeld beim Rechnen). Manches gibt es erst ab einem Rang (`r`) oder wenn eine Welt fertig ist (`a`). **Specials** mit `when:['MM-TT','MM-TT']` sind nur in dieser Zeit im Hangar (Weihnachten, Fasnacht, Frühling, Sommer, Herbst), gekauft bleiben sie für immer. Jeder erreichte Planet bekommt eine Flagge in der Raketenfarbe von diesem Moment. Das erste Warm-up des Tages gibt 10 Sternenstaub Bonus.

## Spielstand

Der Fortschritt wird im Browser des jeweiligen Geräts gespeichert. Mit «Spielstand speichern» lässt er sich als JSON-Datei sichern und auf einem anderen Gerät mit «Spielstand laden» wieder einlesen.

## Neue Levels

Die ganze App steckt in `index.html`. Ein neues Level ist ein Eintrag in der Liste `LEVELS` (siehe Kommentar im Code). Die `id` eines Levels nie ändern, sonst gehen die gespeicherten Sterne verloren.
