# Schulferien und Feiertage in Nordrhein-Westfalen 2025 bis 2030

Alle amtlich festgelegten Schulferien und alle gesetzlichen Feiertage in NRW als CSV, JSON und Kalenderdatei. Kostenlos, ohne Anmeldung, maschinenlesbar.

*School holidays and public holidays in North Rhine-Westphalia, Germany, 2025–2030, as CSV, JSON and iCalendar. Licence: CC BY 4.0.*

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25629472.svg)](https://doi.org/10.5281/zenodo.25629472)

Fassung 1.0.0, Stand 25.12.2026. Zusammengestellt von [Ferien NRW](https://ferien-nrw.com/). Kein Angebot einer Behörde.

## Dateien

| Datei | Inhalt |
|---|---|
| `daten/schulferien-nrw.csv` | 27 Ferienzeiträume, Weihnachten 2024/25 bis Sommer 2030 |
| `daten/feiertage-nrw.csv` | 66 gesetzliche Feiertage, 11 je Jahr |
| `daten/bewegliche-ferientage-nrw.csv` | Zahl der beweglichen Ferientage je Schuljahr |
| `daten/ferien-und-feiertage-nrw.json` | alle drei Tabellen in einer Datei, mit Quellen |
| `daten/schulferien-nrw.ics`, `daten/feiertage-nrw.ics` | Kalenderdateien zum Importieren |
| `datapackage.json` | Beschreibung aller Spalten (Frictionless Data Package) |

CSV: UTF-8, Komma als Trennzeichen, Datum als JJJJ-MM-TT.

## Spalten

**Schulferien**

| Spalte | Bedeutung |
|---|---|
| `schuljahr` | Schuljahr, das mit den Sommerferien endet (siehe Hinweise) |
| `ferien` | Oster-, Pfingst-, Sommer-, Herbst- oder Weihnachtsferien |
| `erster_ferientag`, `letzter_ferientag` | amtliche Termine, beide Tage gehören zu den Ferien |
| `erster_wochentag`, `letzter_wochentag` | berechnet |
| `kalendertage` | alle Tage vom ersten bis zum letzten Ferientag, mit Wochenenden und Feiertagen |
| `schulfreie_werktage` | Montag bis Freitag in den Ferien, ohne gesetzliche Feiertage |
| `erster_schultag_danach` | nächster Tag von Montag bis Freitag, der kein Feiertag ist |

**Feiertage**

| Spalte | Bedeutung |
|---|---|
| `jahr`, `datum`, `wochentag`, `feiertag` | Tag und Name |
| `art` | `fest` (gleiches Datum jedes Jahr) oder `beweglich` (hängt von Ostern ab) |
| `am_wochenende` | `ja`, wenn der Tag auf Samstag oder Sonntag fällt |
| `in_ferien` | Ferien, in die der Feiertag fällt, sonst leer |

## Hinweise

- **Schuljahr:** Die Sommerferien stehen hier beim Schuljahr, das mit ihnen endet. Die amtliche Tabelle führt sie am Anfang des folgenden Schuljahres auf. Die Termine selbst sind gleich.
- **Bewegliche Ferientage** legt jede Schule selbst fest. Der Datensatz nennt nur ihre Anzahl. Sie sind auch in `erster_schultag_danach` nicht berücksichtigt.
- **Erster Schultag:** Für Kinder, die eingeschult werden oder die Schule wechseln, kann er später liegen.
- **Pfingstferien:** 2028 und 2030 gibt es in NRW keine, in den übrigen Jahren einen Tag.
- **Noch offen:** Herbst- und Weihnachtsferien 2030 sind noch nicht festgelegt und fehlen deshalb.
- **Ostersonntag und Pfingstsonntag** sind in NRW keine gesetzlichen Feiertage und stehen nicht in der Liste.

## Quellen und Prüfung

- Schulferien: [BASS 12-65 Nr. 1](https://bass.schule.nrw/19662.htm), Ordnung der Ferien für die Schuljahre 2024/2025 bis 2029/2030, Ministerium für Schule und Bildung NRW
- Feiertage: [Feiertagsgesetz NW](https://recht.nrw.de/lmi/owa/br_bes_text?sg=2&menu=1&bes_id=3367&aufgehoben=N&anw_nr=2)

Die Feiertage werden zusätzlich mit einer zweiten, unabhängigen Berechnung verglichen, ebenso Wochentage, Tageszahlen und die Übereinstimmung aller Dateiformate. Verbindlich sind immer die amtlichen Quellen.

## Lizenz und Namensnennung

[Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.de). Du darfst die Daten nutzen, weitergeben und verändern, auch gewerblich, wenn du die Quelle nennst und Änderungen kenntlich machst:

> Quelle: Ferien NRW (ferien-nrw.com), CC BY 4.0

In wissenschaftlichen Arbeiten bitte mit DOI:

> Assai, Hubert (2026): Schulferien und gesetzliche Feiertage in Nordrhein-Westfalen 2025 bis 2030. Fassung 1.0.0. Zenodo. https://doi.org/10.5281/zenodo.25629473

Diese DOI gehört zur Fassung 1.0.0. Auf die jeweils neueste Fassung führt https://doi.org/10.5281/zenodo.25629472.

Die Lizenz gilt nur für diesen Datensatz, nicht für die Website, ihre Texte, Kalenderbilder und PDF-Dateien. Die amtlichen Termine selbst sind frei.

## Fehler gefunden?

Bitte ein Issue anlegen oder über das [Impressum](https://ferien-nrw.com/impressum/) melden. Änderungen stehen in [CHANGELOG.md](CHANGELOG.md).
