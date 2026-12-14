# KNAST TD – Ultimate

Ein eigenständiges, mobiles Tower-Defense-Spiel als einzelne HTML-Datei. Häftlinge versuchen aus dem Gefängnis auszubrechen; platziere Mauern, Wachen, Kameras, Maschinengewehre, Sniper und Taser, um den Ausbruch zu verhindern.

## Starten

`index.html` kann direkt im Browser geöffnet werden. Es werden keine Build-Schritte, Frameworks oder Server benötigt. Für lokale Entwicklung kann beispielsweise ein einfacher HTTP-Server verwendet werden:

```bash
python3 -m http.server 8080
```

Danach `http://localhost:8080` öffnen.

## Steuerung

- Werkzeug auswählen und anschließend auf das Spielfeld tippen oder klicken, um zu bauen.
- Doppelklick auf einen Turm verbessert ihn.
- Rechtsklick oder langes Drücken entfernt Gebäude.
- Mausrad bzw. Pinch-Geste verändert den Zoom.
- Pause und Ton lassen sich im Kopfbereich umschalten.

## Bearbeitung durch Menschen und KIs

Die komplette Spiellogik befindet sich bewusst in `index.html`, damit Änderungen schnell nachvollziehbar und ohne Toolchain möglich sind. Beim Bearbeiten sollten insbesondere diese Bereiche beachtet werden:

- `towerTypes`: Werte und Eigenschaften der Verteidigungsgebäude
- `inmateArchetypes`: Gegnertypen und ihre Schwierigkeit
- `placeBuilding`, `removeBuilding`, `upgradeTower`: Bauen und Aufwerten
- `spawnInmate`, `updateInmates`, `updateTowers`: Spielsimulation
- `draw`: Darstellung auf dem Canvas
- `gameLoop`: Hauptschleife mit fester Simulationszeitschrittweite

Nach jeder Änderung sollte das Spiel im Browser geöffnet und auf Desktop und Mobilgerät getestet werden.

## Projektstatus

Version 1.0 – aus einem bereitgestellten HTML-Spielcode übernommen und für die gemeinsame Weiterbearbeitung als eigenes GitHub-Repository vorbereitet.
