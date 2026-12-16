# Piano Game

Eine einfache Umsetzung des Spiels **Piano Tiles** im Browser: Noten
(„Tiles") fallen auf vier Bahnen herunter und müssen im richtigen Moment
mit der passenden Taste getroffen werden, um Punkte zu sammeln. Ziel ist
es, so viele Noten wie möglich zu treffen, bevor das Spiel endet.

Ein kleines Lernprojekt mit HTML5, CSS und Vanilla JavaScript (Canvas) —
keine Build-Tools, keine Abhängigkeiten.

## Funktionen

- **4 Bahnen**, gesteuert mit den Tasten **A**, **S**, **D** und **F**
- **Punktesystem**: Jeder korrekt getroffene Tile erhöht den Punktestand
- **Start/Pause** über den START-Button (wechselt zu PAUSE)
- **Hintergrundmusik** (`MUSIC.mp3`) während des Spiels

## Spielen

```bash
git clone https://github.com/Sharkofwitch/Piano-Game.git
cd Piano-Game
```

Dann `index.html` im Browser öffnen — oder das Verzeichnis über einen
lokalen Webserver ausliefern (z. B. VS Code Live Server).

| Taste | Bahn |
| --- | --- |
| **A** | 1 |
| **S** | 2 |
| **D** | 3 |
| **F** | 4 |

## Dateien

| Datei | Beschreibung |
| --- | --- |
| `index.html` | Seite und Canvas-Elemente |
| `game.js` | Spiellogik (Tiles, Punkte, Steuerung) |
| `MUSIC.mp3` | Hintergrundmusik |

## Mögliche Erweiterungen

- Touch-Steuerung für mobile Geräte
- Punkte speichern und Rangliste
- Schwierigkeitsgrade

## Lizenz

MIT — siehe [LICENSE](LICENSE).
