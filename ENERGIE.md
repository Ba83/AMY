# Energienetz in AMY (ab 3.7)

Das Energienetz zeigt auf einen Blick, **welche Geräte gerade Strom ziehen**, **wo im Haus** das passiert und **wie voll die Akkus** deiner Funkgeräte sind. Die Karte ist animiert und liest alle 5 Sekunden neu, solange sie offen ist.

## Öffnen

Sag zum Beispiel:

- „Zeig mir die Energie“
- „Was verbraucht gerade Strom?“
- „Wie hoch ist der Verbrauch?“
- „Zeig mir die Batteriestände“

„Schließen“ macht die Karte wieder zu. Die ganze Karte lässt sich nach oben und unten wischen.

## Aufbau

| Teil | Inhalt |
|---|---|
| **ENERGIENETZ // LIVE** | Überschrift, rechts oben die Gesamtleistung |
| **Holo-Haus** | Das mitgelieferte Hausbild (oder dein eigenes). Vom Zählerkasten am Strommast fließt der Strom als laufende Strichlinie zu jedem aktiven Gerät. Jedes Gerät hat eine Plakette mit seiner Leistung, jeder Akku eine mit seinem Ladestand. Am Mast steht die Gesamtleistung |
| **Geräteliste** | Alle Geräte in zwei Spalten mit Symbol und Leistung. Aktive zuerst, ausgeschaltete grau mit 0 W |
| **BATTERIEGERÄTE** | Alle Akkus in Prozent, der schwächste zuerst. Rechts oben „ALLE OK“ oder wie viele schwach sind |
| **Kennzahlen** | AKTIVE GERÄTE (z. B. 11 / 13) · GRÖSSTER VERBRAUCHER · HOCHRECHNUNG / TAG (bei gleichbleibender Leistung) · KOSTEN / TAG |

**Farben:** Cyan = unter 50 W · Orange = ab 50 W · Grau = aus. Akkus: Cyan = gut, Gelb bis 45 %, Rot bis 20 %.

**Zimmer:** AMY nimmt die Räume (Bereiche), die du den Geräten in Home Assistant zugewiesen hast, bis zu sechs, sortiert nach Verbrauch. Geräte ohne Raum landen im Zimmer „Haus“.

## Hausbild

AMY bringt ein **eigenes Hausbild** mit: ein leuchtendes 3D-Haus mit Wohnzimmer, Bad, Schlafzimmer, Küche, Flur, Server-Schrank und Stromanschluss am Mast. Darauf setzt AMY die Plaketten automatisch an die passende Stelle, nach Gerätename oder Raum:

| Stelle im Bild | erkannt an |
|---|---|
| Wohnzimmer (Fernseher, Bilder, Sofa) | Bravia, Fire TV WZ, Rahmen L/R, Konvektor, „WZ“, Wohnzimmer |
| Bad | Alibert, Spiegel, Waschmaschine, Wassermelder, Bad |
| Server-Schrank | Server, Futro, NAS, Router, Home Assistant |
| Schlafzimmer | Samsung TV, Fire TV SZ, „SZ“, Schlafzimmer |
| Küche | Küchenzeile, Küchenregal, Airfryer, Kaffee, Küche |
| Flur / Eingang | Haustür, Flur |
| Zählerkasten am Mast | Gesamtleistung, von hier fließt der Strom zu den Geräten |

Passt eine Stelle nicht, lege sie selbst fest, in Prozent von links und von oben im Bild:

```
sensor.konvektor_power = Konvektor @ 22,58
netz @ 85,53
```

**Eigenes Bild statt des mitgelieferten:** Bild in Home Assistant in den Ordner `www` legen und im SETUP unter **ENERGIE → Hausbild** den Pfad eintragen, z. B. `/local/energie/haus.png`. Die Plaketten setzt du dann mit `@ x,y`.

**Ohne Bild:** `zeichnen` eintragen. Dann baut AMY das Haus selbst aus den Räumen in Home Assistant.

## Voraussetzungen

- **Home Assistant** ist im SETUP verbunden (Adresse und Token).
- Für Geräte: **Powercalc** (HACS) oder andere Leistungssensoren in Watt (`W`) bzw. Kilowatt (`kW`).
- Für Akkus: Sensoren mit Geräteklasse `battery` und Einheit `%` (liefern ZHA, Zigbee2MQTT und viele andere Integrationen von selbst).

## So wählt AMY die Geräte aus

1. Stehen im SETUP unter **ENERGIE** Geräte, nimmt AMY genau diese.
2. Sonst alle Leistungssensoren, die **Powercalc** angelegt hat (erkannt an `calculation_mode` bzw. `source_entity`).
3. Gibt es kein Powercalc, alle Sensoren in W oder kW.

Summen- und Gruppensensoren wie *All standby power* oder *Gesamt* zählt AMY nicht als eigenes Gerät.

## Einstellungen (SETUP → ENERGIE)

| Feld | Beispiel | Wirkung |
|---|---|---|
| Geräte auf der Energiekarte | `sensor.kodi_power = Fire TV WZ @ 30,55` | eigene Auswahl, eine Zeile pro Gerät; Name und Lage optional |
| Als aktiv zählen ab (Watt) | `1` | darunter gilt ein Gerät als aus |
| Akkustände anzeigen | an | Akku-Plaketten und BATTERIEGERÄTE ein/aus |
| Akkus nur anzeigen bis (Prozent) | `30` | nur Akkus bis 30 %; `100` = alle |
| Strompreis (€ pro kWh) | `0.35` | für KOSTEN / TAG |
| Hausbild | leer · `/local/energie/haus.png` · `zeichnen` | leer = mitgeliefertes Hausbild, Pfad = eigenes Bild, `zeichnen` = Haus aus deinen Räumen |

Alles wird mit **EINSTELLUNGEN SICHERN** mitgesichert.

## Häufige Fragen

**„Ich finde keine Leistungssensoren.“** In Home Assistant fehlen Sensoren in W. Richte Powercalc ein oder trage vorhandene Leistungssensoren (z. B. von Steckdosen) im SETUP ein.

**Alle Geräte stehen im Zimmer „Haus“.** Den Geräten ist in Home Assistant kein Bereich zugewiesen. Bereich im Gerät oder in der Entität setzen.

**Die Hochrechnung stimmt nicht mit dem Zähler überein.** Sie rechnet die aktuelle Leistung auf 24 Stunden hoch und zählt nur Geräte mit Leistungssensor.

**Ein eigenes Bild erscheint nicht.** Pfad prüfen: Eine Datei in `www/energie/haus.png` heißt in AMY `/local/energie/haus.png`. Im Fehlerbericht steht unter „Energie“, was beim Laden schiefging.
