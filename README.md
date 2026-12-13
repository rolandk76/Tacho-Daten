# Tacho-Daten

Tempolimit-Pakete für die iPhone-App **Tacho**. Die App lädt je Land ein Paket und bestimmt das
Tempolimit damit auf dem iPhone, ohne den Standort zu senden.

Die Pakete liegen als Release-Dateien vor, je Release ein Stand:

- `manifest.json`: Übersicht mit Land, Stand, Größe, SHA-256-Prüfsumme und Adresse jedes Pakets
- `<LAND>.tsl`: Straßen mit Tempolimit-Angaben eines Landes in Kacheln von 0,05°

Länder: DE, AT, CH, NL, BE, LU, FR, IT, ES, PL. Die App fragt
`releases/latest/download/manifest.json` ab.

## Quelle und Lizenz

Die Daten stammen aus OpenStreetMap, aufbereitet aus den Länderauszügen von Geofabrik.

**© OpenStreetMap-Mitwirkende.** Die Daten stehen unter der
[Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/); der Lizenztext
steht in [LICENSE](LICENSE). Siehe auch <https://www.openstreetmap.org/copyright>.

Die Pakete sind eine abgeleitete Datenbank im Sinne der ODbL und stehen unter derselben Lizenz.
Angaben ohne Gewähr – Verkehrszeichen gehen vor.

---

# Tacho data

Speed limit packages for the iPhone app **Tacho**, one per country, built from OpenStreetMap data.
Map data © OpenStreetMap contributors, available under the Open Database License (ODbL) 1.0
(see [LICENSE](LICENSE)). No guarantee – road signs take precedence.
