<p align="center">
  <a href="README.md">Русский</a> | <a href="README.en.md">English</a> | <b>Deutsch</b>
</p>

# Gedruckte 4-Element-Yagi-Uda-Antenne für 868 MHz (FR-4)

Kompakte gerichtete 4-Element-Yagi-Uda-Leiterplattenantenne für das **868-MHz**-ISM-Band auf Standard-**FR-4-Substrat (1.6 mm)**. Dieses Repository enthält die erhaltenen Simulationsergebnisse aus **CST Studio Suite**, Fertigungs-**Gerber-Dateien** (Export aus Altium Designer 25.8.1) sowie Fotos und **NanoVNA**-Messungen des gefertigten Prototyps.

> **Hinweis zum Projektstand:** die ursprünglichen Quelldateien (`.cst`, `.xmcd`, `.pcbdoc`) sind mit der Zeit verloren gegangen, daher sind hier nur die erhaltenen Simulationsdiagramme, Gerber-Dateien und Messfotos veröffentlicht. Ein fertiges Gerber-Archiv ist zusätzlich im [Release v1.0.0](https://github.com/ilyakorni/yagi-uda-868mhz/releases/tag/v1.0.0) hinterlegt.

## Inhalt

- [Repository-Struktur](#repository-struktur)
- [Geometrie und Leiterplattendaten](#geometrie-und-leiterplattendaten)
- [Wichtiger Fertigungshinweis](#wichtiger-fertigungshinweis)
- [Simulationsergebnisse (CST Studio Suite)](#simulationsergebnisse-cst-studio-suite)
- [Vergleich: CST Studio vs. NanoVNA](#vergleich-cst-studio-vs-nanovna)
- [Fotos des Prototyps](#fotos-des-prototyps)
- [Lizenz](#lizenz)

## Repository-Struktur

```text
├── .gitignore
├── LICENSE                          # CERN-OHL-P v2.0
├── README.md                        # Russische Dokumentation
├── README.en.md                     # Englische Dokumentation
├── README.de.md                     # Deutsche Dokumentation
├── cad/
│   └── gerber/                      # Gerber-Fertigungsdaten (Altium Designer 25.8.1)
│       ├── Yagi_Copper_Signal_Top.gbr
│       ├── Yagi_Copper_Signal_Bot.gbr  # Leer (blankes FR-4 auf der Unterseite geplant)
│       ├── Yagi_Legend_Top.gbr
│       ├── Yagi_Legend_Bot.gbr
│       ├── Yagi_Paste_Top.gbr
│       ├── Yagi_Paste_Bot.gbr
│       ├── Yagi_Profile.gbr
│       ├── Yagi_Soldermask_Top.gbr
│       └── Yagi_Soldermask_Bot.gbr
└── docs/
    └── images/                      # CST-Plots, Layer-Vorschauen und Prototyp-Fotos
```

## Geometrie und Leiterplattendaten

Leiterplattenparameter laut Bestellspezifikation:

| Parameter | Wert |
|---|---|
| Platinenabmessungen | `142 × 209.1 mm` |
| Substratmaterial | `FR-4`, Dicke `1.6 mm` |
| Kupferdicke | `1 oz` |
| Oberfläche | `HASL` |
| Lötstopplack | keiner (`Soldermask: None`) |
| Bestückungsdruck (Bestellung) | `White` |
| Befestigung | 2 Laschen mit Bohrungen auf der Reflektorseite |

Exakte Abmessungen der Kupferelemente aus `cad/gerber/Yagi_Copper_Signal_Top.gbr`:

| Element | Länge (mm) | Breite (mm) | Hinweis |
|---|---|---|---|
| Reflektor | `140.00` | `2.01` | Durchgehender Leiter |
| Speisedipol (linker Arm) | `61.24` | `1.60` | Speisespalt `~0.99 mm` |
| Speisedipol (rechter Arm) | `60.25` | `1.60` | Direkt angelötetes Koaxialkabel |
| Direktor 1 | `122.48` | `1.60` | Parasitäres Element |
| Direktor 2 | `122.48` | `1.60` | Parasitäres Element |

<p align="center">
  <img src="docs/images/pcb_layout_top_preview.png" alt="Vorschau Oberseite der Leiterplatte" width="320">
  &nbsp;&nbsp;
  <img src="docs/images/pcb_layout_bottom_preview.png" alt="Vorschau Unterseite der Leiterplatte" width="320">
</p>

## Wichtiger Fertigungshinweis

> **Achtung:** die Antenne wurde als **einseitige Leiterplatte** (blankes FR-4 auf der Unterseite) entworfen — die Datei `Yagi_Copper_Signal_Bot.gbr` ist vollständig leer. Die Bestellung wurde jedoch als zweilagige Platine ohne Lötstopplack (`Soldermask: None`) bearbeitet, und der Hersteller lieferte eine vollflächige **offene verzinnte Kupferschicht auf der Unterseite** (siehe Vorschau oben).
>
> Diese unerwünschte Kupferschicht musste vor den Messungen vorsichtig von Hand mit einem Skalpell entfernt werden. Bei einer Neubestellung sollte ausdrücklich **1 layer / single-sided, bare FR-4 bottom side (no copper on bottom)** angegeben werden.

## Simulationsergebnisse (CST Studio Suite)

3D-Modell der 4-Element-Yagi-Uda-Antenne in CST Studio Suite mit diskretem Port im Speisespalt des Dipols:

<p align="center">
  <img src="docs/images/yagi_3d_model_cst.png" alt="3D-Modell der 868-MHz-Yagi-Uda-Antenne in CST Studio Suite" width="760">
</p>

Frequenzgänge im Bereich 700–1000 MHz (`S1,1`, `VSWR`, Eingangsimpedanz `Z1,1`):

<p align="center">
  <img src="docs/images/s11_simulation.png" alt="Simulierter S1,1-Verlauf in CST" width="760"><br>
  <img src="docs/images/vswr_simulation.png" alt="Simulierter VSWR-Verlauf in CST" width="760"><br>
  <img src="docs/images/impedance_simulation.png" alt="Simulierte Eingangsimpedanz Z1,1 in CST" width="760">
</p>

Fernfeld-Richtdiagramm bei **868 MHz**:

| Parameter (Farfield @ 868 MHz) | Wert |
|---|---|
| Strahlungswirkungsgrad (`Rad. Effic.`) | `0.7293` (`72.9%`) |
| Gesamtwirkungsgrad (`Tot. Effic.`) | `0.6644` (`66.4%`) |
| Max. Feldstärke (`Emax`, `r = 40000 m`) | `0.0003480 V/m` |
| Hauptkeulenrichtung (`Phi = 90°`) | `90.0°` |
| Öffnungswinkel (`-3 dB`) | `68.7°` |
| Nebenkeulendämpfung (`SLL`) | `-11.0 dB` |

<p align="center">
  <img src="docs/images/farfield_3d_868mhz.png" alt="3D-Fernfeld-Richtdiagramm E-Field bei 868 MHz" width="760"><br>
  <img src="docs/images/farfield_polar_phi90_868mhz.png" alt="Polares Fernfelddiagramm bei 868 MHz (Phi=90°)" width="680">
</p>

## Vergleich: CST Studio vs. NanoVNA

Bei **869.08 MHz** stimmen Simulation und reale Messung am NanoVNA sehr gut überein:

| Parameter | CST Studio (`869.08 MHz`) | NanoVNA (`869.075 MHz`) |
|---|---|---|
| VSWR | `1.864` | `1.780` |
| `Re(Z1,1)` (Ω) | `28.85` | `30.49` |
| `Im(Z1,1)` (Ω) | `-11.43` | `-11.86` |
| `S1,1` (dB) | `-10.41` | — *(Bildschirm zeigt SWR und Smith-Diagramm)* |

<p align="center">
  <img src="docs/images/nanovna_s11_869mhz.jpg" alt="NanoVNA-Messung der Antenne bei 869.075 MHz" width="680">
</p>

## Fotos des Prototyps

Gefertigte Platine (nach dem Entfernen der unerwünschten Kupferschicht auf der Rückseite und dem Anlöten der Koaxialeinspeisung) sowie Außenmontage an einem Polypropylen-Mast:

<p align="center">
  <img src="docs/images/pcb_fabricated_front.jpg" alt="Gefertigte 868-MHz-Yagi-Uda-Leiterplatte" width="420">
  &nbsp;&nbsp;
  <img src="docs/images/antenna_outdoor_mast.jpg" alt="Antenne auf einem Polypropylen-Mast im Freien" width="420">
</p>

## Lizenz

Dieses Projekt steht unter der **CERN Open Hardware Licence Version 2 - Permissive (`CERN-OHL-P-2.0`)**. Der vollständige Lizenztext befindet sich in der Datei [LICENSE](LICENSE).
