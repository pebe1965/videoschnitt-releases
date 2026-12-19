# Videoschnitt

Ein einfaches Schnittprogramm für Mac und Windows, das vollständig auf dem eigenen Rechner läuft:
Timeline mit Video- und Tonspuren, Titel, Übergänge, Farbkorrektur mit LUTs, Zoom, Zuschnitt und Tempo,
Musik und Lautstärke, automatisches Kürzen von Pausen, Vorlagen und Export als MP4.

Dieses Repository enthält nur die Installer. Die installierte App sucht hier nach neuen Versionen
und aktualisiert sich auf Wunsch selbst.

## Download

| System | Datei |
| --- | --- |
| Mac mit Apple Silicon, macOS 12 oder neuer | [Videoschnitt-Mac.dmg](https://github.com/pebe1965/videoschnitt-releases/releases/latest/download/Videoschnitt-Mac.dmg) |
| Windows 10 oder 11, 64 Bit | [Videoschnitt-Windows-Setup.exe](https://github.com/pebe1965/videoschnitt-releases/releases/latest/download/Videoschnitt-Windows-Setup.exe) |

Alle Versionen mit Versionshinweisen stehen unter [Releases](https://github.com/pebe1965/videoschnitt-releases/releases).

## Installation

- **Mac:** DMG öffnen und „Videoschnitt“ in den Ordner „Programme“ ziehen.
- **Windows:** Setup ausführen und dem Assistenten folgen. Der Installer ist nicht signiert; meldet sich Windows,
  führt „Weitere Informationen“ → „Trotzdem ausführen“ weiter.

Projekte, Vorlagen und Einstellungen bleiben bei jeder Aktualisierung erhalten.

## Mitgeliefertes FFmpeg

Die Installer enthalten die Programme `ffmpeg` und `ffprobe` (FFmpeg 9.1) unverändert. FFmpeg steht in diesen
Fassungen unter der [GNU General Public License, Version 3](https://www.gnu.org/licenses/gpl-3.0.html);
Quelltext und Projekt: [ffmpeg.org](https://ffmpeg.org). Die Programme stammen von
[ffmpeg.martin-riedl.de](https://ffmpeg.martin-riedl.de) (Mac) und [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) (Windows).
