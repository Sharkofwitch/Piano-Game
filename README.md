<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-v2-dark.svg">
  <img src="assets/readme/hero-v2-light.svg" width="100%" alt="Piano Game — Piano Tiles im Browser">
</picture>

<p align="center"><sub>HTML5 · CSS · VANILLA JAVASCRIPT · CANVAS · MIT</sub></p>

Eine einfache Umsetzung des Spiels **Piano Tiles** im Browser: Noten
(„Tiles") fallen auf vier Bahnen herunter und müssen im richtigen Moment
mit der passenden Taste getroffen werden, um Punkte zu sammeln. Ziel ist
es, so viele Noten wie möglich zu treffen, bevor das Spiel endet.

Ein kleines Lernprojekt mit HTML5, CSS und Vanilla JavaScript (Canvas) —
keine Build-Tools, keine Abhängigkeiten.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/divider-v2-dark.svg">
  <img src="assets/readme/divider-v2-light.svg" width="100%" alt="">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/header-funktionen-v2-dark.svg">
  <img src="assets/readme/header-funktionen-v2-light.svg" width="100%" alt="01 Funktionen">
</picture>

- **4 Bahnen**, gesteuert mit den Tasten **A**, **S**, **D** und **F**
- **Punktesystem**: Jeder korrekt getroffene Tile erhöht den Punktestand
- **Start/Pause** über den START-Button (wechselt zu PAUSE)
- **Hintergrundmusik** (`MUSIC.mp3`) während des Spiels

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/chips-v2-dark.svg">
  <img src="assets/readme/chips-v2-light.svg" width="100%" alt="Technik: HTML5, CSS, Vanilla JavaScript, Canvas">
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/header-spielen-v2-dark.svg">
  <img src="assets/readme/header-spielen-v2-light.svg" width="100%" alt="02 Spielen">
</picture>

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

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/header-dateien-v2-dark.svg">
  <img src="assets/readme/header-dateien-v2-light.svg" width="100%" alt="03 Dateien">
</picture>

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

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/footer-v2-dark.svg">
  <img src="assets/readme/footer-v2-light.svg" width="100%" alt="Jakob Szarkowicz · @Sharkofwitch">
</picture>
