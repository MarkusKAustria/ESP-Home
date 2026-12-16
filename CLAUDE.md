# CLAUDE.md

Hinweise für Claude Code zu diesem Repository.

## Projekt

ESPHome-Firmware für die Steuerung einer 9-kW-Heizpatrone im Pufferspeicher, mit eigener Steuerplatine.

| Pfad | Inhalt |
|------|--------|
| `heizpatrone.yaml` | die komplette Firmware (ESP32-S3-DevKitC-1 N16R8, Display 2,8" ILI9341, Touch XPT2046) |
| `README.md` | Anwender-Doku: Funktion, Entitäten, Display, Hardware, Einrichtung |
| `hardware/README.md` | Doku der Steuerplatine (Klemmen, Jumper, Stückliste, Montage) |
| `hardware/*.epro2`, `Gerber_PCB1.zip`, `BOM_Board1.xlsx`, `schaltplan/*.svg` | Exporte aus EasyEDA Pro, vom Nutzer geliefert |
| `docs/` | Display-Vorschau, Schaltungsvorschlag, Leistungsteil, 3D-Ansicht der Platine |
| `secrets.yaml.example` | Vorlage; die echte `secrets.yaml` ist per `.gitignore` ausgeschlossen |

Die Heizpatrone hat 3 Elemente zu je 3 kW. K1/K3/K5 schalten die Phasen, K2/K4/K6 schalten das Elementende zwischen N (Stern, 1 kW) und Nachbarphase (Dreieck, 3 kW). Daraus ergeben sich die Stufen 0–7 und 9 kW. K7/K8 sind frei aus Home Assistant schaltbar.

## Sprache und Stil

- Doku, YAML-Kommentare und Commit-Meldungen auf **Deutsch**, mit echten Umlauten.
- Commit-Meldung: kurze Betreffzeile, dann Stichpunkte; bei Logikänderungen eine Zeile „Geprüft: …“.
- Ändert sich das Verhalten der YAML, das README im selben Commit nachziehen: Funktionsbeschreibung, Tabelle „Entitäten in Home Assistant“, „Einrichtung“, „Anpassen“ und bei Display-Änderungen `docs/display-vorschau.png`.

## Regeln, die nicht verletzt werden dürfen

- **K2/K4/K6 nur stromlos umschalten.** Geschaltet wird ausschließlich im Skript `relais_schalten`: Phasenrelais K1/K3/K5 aus → `umschaltpause` → K2/K4/K6 → Pause → Phasenrelais ein. `k1`–`k6` bleiben `internal: true` mit `restore_mode: ALWAYS_OFF` und werden nirgends sonst direkt geschaltet. In Home Assistant sind sie nur als Binärsensoren sichtbar.
- **Übertemperatur** schaltet in jeder Betriebsart ab; fehlt der Messwert des Max-Fühlers, bleibt ebenfalls alles aus. Sie ersetzt nicht den STB der Patrone, so steht es auch in der Doku.
- **Automatik ohne Zählerwert** oder ohne Verbindung zu Home Assistant schaltet nach der Ausschaltverzögerung ab.
- **GPIOs:** nicht verwenden: 0/3/45/46 (Strapping), 19/20 (USB), 26–37 (Flash/PSRAM), 38/48 (RGB-LED), 43/44 (UART). Reserve: 39–42. Die Belegung entspricht der Platine; Pins nur ändern, wenn sich auch die Platine ändert.
- Die ESP32-S3-GPIOs vertragen keine 5 V: Fühler und Display laufen an VT = 3,3 V (Jumper H3 auf *3,3V – VT*).

## Fachliche Konventionen

- **Stromzähler:** `netz_sensor` liefert die Leistung am Netzanschluss in W, **positiv = Netzbezug, negativ = Einspeisung**. Verfügbare Leistung = geschaltete Heizleistung (`ist_leistung`) − Zählerwert, weil die Heizpatrone im Zählerwert schon enthalten ist.
- **Stufen:** `stufen_leistung` und `stufen_relais` (Reihenfolge K1 … K6) gehören zusammen; die Optionen von „Handleistung“ müssen dieselbe Reihenfolge haben.
- **Fühler-Offsets** (`offset_max`, `offset_speicher_1` … `5`) sind bewusst nur in der YAML einstellbar, nicht in Home Assistant oder am Display.
- **Startwerte** in `substitutions` gelten nur beim ersten Flashen; danach gelten die gespeicherten Werte.
- **Display:** `rotation: 270` und `touch_mirror_x/y: "false"`, weil das Display auf der Platine um 180° gedreht eingebaut ist. Nicht ohne Rückfrage ändern.
- **Touch-Knöpfe:** Die `knopf_…`- und `einstellungen_layout`-Werte gelten für Zeichnen und Touch-Auswertung gemeinsam.

## Prüfen

Konfiguration (mit ESPHome 2026.10.2 getestet):

```bash
pip install esphome==2026.10.2
cp secrets.yaml.example secrets.yaml
esphome config heizpatrone.yaml   # muss mit "Configuration is valid!" enden
```

Logik und Display wurden bisher in einer **Host-Simulation** getestet. Die Skripte dafür liegen nicht im Repo; das Vorgehen:

- Kopie der YAML umbauen: `esp32`/`psram` → `host:`; `wifi`, `ota`, `spi`, `one_wire`, `touchscreen` entfernen; GPIO-Relais → `template`-Switches; LEDC → `template`-Output; DS18B20 → `homeassistant`-Sensoren mit `internal: false`; `mipi_spi` → `sdl` (headless, 320 × 240) mit Snapshot-Button; Touch → API-Aktion, die das Skript `beruehrung` aufruft.
- `esphome compile --only-generate`, dann die Quellen mit `g++ -std=gnu++20 -DUSE_HOST` und SDL2 bauen.
- Mit `aioesphomeapi` steuern: HA-Zustände senden (Zähler, Fühler), Entitäten lesen, Touch auslösen. Snapshots landen in `$ESPHOME_SNAPSHOT_DIR`.
- `docs/display-vorschau.png`: 6 Snapshots (Automatik, Hand, Aus / Betriebsart wählen, Einstellungen, Übertemperatur) im Raster 3 × 2, ×2 mit Nearest-Neighbor skaliert, 40 px weißer Abstand, als Palette-PNG (≈ 17 KB).

`docs/schaltplan-steuerung.svg` und `docs/leistungsteil.svg` stammen aus einem Generator-Skript, das nicht im Repo liegt. Änderungen direkt im SVG vorsichtig vornehmen und das Ergebnis gerendert ansehen.

## Hardware-Dateien

- `.epro2`, Gerber, BOM und Schaltplan-SVGs nur durch neue Exporte des Nutzers ersetzen, nie selbst bearbeiten.
- Bei neuen Exporten vor dem Übernehmen prüfen, ob Netze und Bauteile zum Schaltplan bzw. zur Platine passen, und `hardware/README.md` nachziehen.

## Git und GitHub

- Das Repository heißt `MarkusKAustria/ESP-Home`; der alte Name `MarkusKAuatria/ESP-Home` leitet weiter.
- Gearbeitet wird auf einem eigenen Branch; Änderungen dort committen und pushen.
- PR und Merge nach `main` nur auf ausdrückliche Anweisung des Nutzers. Kein Force-Push.
- `secrets.yaml` und `.esphome/` nie committen.
