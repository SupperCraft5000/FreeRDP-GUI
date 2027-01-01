# FreeRDP-GUI

Einfache grafische Oberfläche für den Remotedesktop-Client `xfreerdp3` unter Linux, mit Verbindungsprofilen und Desktop-Startern.

## Voraussetzungen

- Python 3.8 oder neuer mit Tkinter (Debian/Ubuntu: Paket `python3-tk`)
- FreeRDP 3 (`xfreerdp3`; Debian/Ubuntu: Paket `freerdp3-x11`)

## Start

```sh
python3 xfreerdp_gui.py
```

Für einen Eintrag im Anwendungsmenü in `xfreerdp_gui.desktop` die Zeile `Exec=python3 /PFAD/ZU/xfreerdp_gui.py` anpassen und die Datei nach `~/.local/share/applications/` kopieren.

## Passwörter

- Gespeicherte Passwörter liegen **im Klartext** auf der Festplatte. Die Dateien sind nur für das eigene Benutzerkonto lesbar. Wer das nicht möchte, schaltet beide Optionen zum Speichern ab.
- Ohne Passwort fragt die GUI beim Verbinden danach. Desktop-Starter ohne Passwort öffnen dafür ein Terminal.
- Das Passwort wird über die Standardeingabe an `xfreerdp3` übergeben und steht nicht in der Prozessliste. Desktop-Starter aus älteren Versionen müssen dafür einmal neu angelegt werden.

## Zertifikate

Ist „Zertifikat ignorieren“ abgeschaltet, merkt sich `xfreerdp3` das Zertifikat beim ersten Verbinden und lehnt spätere Änderungen ab (`/cert:tofu,deny`).

## Speicherorte

| Inhalt | Pfad |
| --- | --- |
| Einstellungen | `~/.config/xfreerdp-gui/config.json` |
| Profile | `~/.config/xfreerdp-gui/profiles/` |
| Startskripte | `~/.local/share/xfreerdp-gui/launchers/` |

## License

Copyright (C) 2026 SupperCraft5000

Licensed under the No-AI-Training Copyleft License 1.0, see [LICENSE](LICENSE).
You may use, modify and share the code, including with AI tools. Using it to train AI models is prohibited.
Third-party components keep their own licenses.
Earlier versions were released under the GPL-3.0.
