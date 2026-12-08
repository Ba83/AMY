<p align="center">
  <img src="banner.svg" alt="A.M.Y. – Always Minding Your home · Sprachassistent für Android und Home Assistant" width="100%">
</p>

<p align="center">
  <b>Version 3.8</b> · Android 6.0 oder neuer · Handy, Tablet und Autoradio · Home Assistant · keine Cloud-Pflicht · by ESPerimente
</p>

---

# A.M.Y. – Always Minding Your home · Sprachassistent für Android und Home Assistant

AMY ist ein persönlicher Sprachassistent für Android-Handys. Sie hört auf ihr Weckwort, steuert Ihr Home Assistant, zeigt Kameras live an, merkt sich Dinge, stellt Timer und antwortet mit einer Butler-Stimme Ihrer Wahl.

In der Mitte des Bildschirms arbeitet ein **neuronales Netz**. Es zeigt live, was AMY gerade hört, erkennt und tut: Begriffe wie `WOHNZIMMER`, `GERÄT: Deckenlampe` oder `AKTION: AN` erscheinen direkt an den Neuronen.

**Der Name:** AMY steht für *Always Minding Your home*, „immer auf Ihr Zuhause achtgebend“. So wie ein treuer Hund. Und tatsächlich: Der Name stammt von der Hündin des Entwicklers.

## Inhalt

1. [Funktionen](#funktionen)
2. [Bildschirmfotos](#bildschirmfotos)
3. [Voraussetzungen](#voraussetzungen)
4. [Installation](#installation)
5. [Ersteinrichtung](#ersteinrichtung)
6. [Die Oberfläche](#die-oberfläche)
7. [Sprachbefehle](#sprachbefehle)
8. [Kameras und Geräte anzeigen](#kameras-und-geräte-anzeigen)
9. [Das Gehirn: freie Fragen](#das-gehirn-freie-fragen)
10. [Stimmen und Charaktere](#stimmen-und-charaktere)
11. [Weckwort](#weckwort)
12. [Gedächtnis](#gedächtnis)
13. [Timer und Erinnerungen](#timer-und-erinnerungen)
14. [Wetter, Termine und Morgen-Briefing](#wetter-termine-und-morgen-briefing)
15. [Energie und Akkus](#energie-und-akkus-ab-37)
16. [Neu in 3.8: Gespräch, Kameras, Tablet und Autoradio](#neu-in-38-gespräch-kameras-tablet-und-autoradio)
17. [Hausgeist](#hausgeist)
18. [Zugriff von unterwegs (Tailscale)](#zugriff-von-unterwegs-tailscale)
19. [Berechtigungen](#berechtigungen)
20. [Datenschutz](#datenschutz)
21. [Fehlerbehebung](#fehlerbehebung)
22. [Bekannte Grenzen](#bekannte-grenzen)
23. [Danke](#danke)
24. [Lizenz](#lizenz)

---

## Funktionen

| Bereich | Was AMY kann |
|---|---|
| 🧠 **Neuronales Netz** | Ein leuchtendes Gehirn aus Neuronen und Synapsen, das sich leicht dreht und live zeigt, was AMY hört, denkt und tut |
| 🎙️ **Sprache** | Mikrofon-Taste oder Weckwort „Amy“, solange die App offen ist |
| 🏠 **Haussteuerung** | Voller Zugriff auf alle Entitäten Ihres Home Assistant: Lichter, Schalter, Heizung, Rollläden, Szenen, Skripte |
| 📷 **Kameras** | „Zeig mir die Kameras“: Livebilder als Fenster direkt im Hauptbild; Person erkannt: Standbild und Ansage (ab 3.8) |
| 💬 **Gesprächsmodus** | Rückfragen ohne Weckwort: „Und im Schlafzimmer?“, „Und wieder aus“, „Mach es etwas wärmer“ (ab 3.8) |
| 📱 **Ansichten** | Handy, Tablet im Querformat (Dauerbetrieb) und Autoradio mit großen Schnellaktionen (ab 3.8) |
| 🎛️ **Bedienkacheln** | Lichter mit Dimmer, Schalter, Thermostate mit − / +, Rollläden mit ▲ ■ ▼ |
| 💬 **Gehirn** | Freie Fragen an den Assist von Home Assistant oder an eine lokale KI (Ollama) |
| 🗣️ **Stimmen** | Handy-Stimmen oder Stimmen aus Home Assistant (Piper, Edge TTS, Home Assistant Cloud …) |
| 🎩 **Charaktere** | Klassisch, Butler, Edwin oder Flink, mit eigener Tonlage und Begrüßung |
| 📝 **Gedächtnis** | „Merk dir …“, „Was weißt du über mich?“, „Vergiss …“ |
| ⏱️ **Timer** | Timer und Erinnerungen, auch bei geschlossener App |
| ☀️ **Infos** | Wetter, Termine und ein Morgen-Briefing aus Home Assistant |
| 📶 **WLAN-Karte** | Router, Mesh und Geräte mit Signalstärke aus der Router-Integration |
| 👻 **Hausgeist** | Erzählt aus dem Logbuch von Home Assistant, was heute im Haus passiert ist |
| 🔔 **Hintergrund** | Hausgeist als Benachrichtigung, Widget, Schnellkachel und (experimentell) Weckwort bei geschlossener App |
| 🔄 **Updates** | AMY meldet neue Versionen von GitHub und lässt sich über die alte Version installieren |
| 💾 **Sicherung** | Einstellungen als Datei sichern und laden, Fehlerbericht ohne Adressen und Token teilen |
| 🪄 **Einrichtung** | Assistent beim ersten Start: Anrede, Home Assistant, Mikrofon |
| 🔦 **Taschenlampe** | Per Taste oder „Taschenlampe an“ |

---

## Bildschirmfotos

<p align="center">
  <img src="oberflaeche.svg" alt="Aufbau des Hauptbildschirms" width="90%">
</p>

<!--
  Echte Bildschirmfotos: Dateien in den Ordner "screenshots" legen
  (Namen siehe README.md). Dann diese Zeilen aktivieren:

<p align="center">
  <img src="hauptbild.png" width="30%">
  <img src="kameras.png" width="30%">
  <img src="setup.png" width="30%">
</p>
-->

---

## Voraussetzungen

- **Android-Handy** mit Android 6.0 oder neuer
- **Home Assistant** im Heimnetz (für Haussteuerung, Kameras, Wetter, Termine)
- **Google-App** oder eine andere Spracherkennung auf dem Handy (für Sprachbefehle)
- *Optional:* Piper oder Edge TTS in Home Assistant (für Butler-Stimmen)
- *Optional:* Ollama im Heimnetz (für eine lokale KI)
- *Optional:* Tailscale (für Zugriff von unterwegs)

Ohne Home Assistant funktionieren Uhrzeit, Timer, Gedächtnis, Taschenlampe und Akku-Anzeige trotzdem.

---

## Installation

1. Unter **[Releases](../../releases)** die neueste Datei `AMY-3.7.apk` herunterladen.
2. Die Datei auf dem Handy öffnen.
3. Android fragt, ob Apps aus dieser Quelle installiert werden dürfen: **erlauben**.
4. **Installieren** antippen.
5. Beim ersten Start fragt AMY nach dem **Mikrofon** (für das Weckwort). Erlauben Sie, was Sie nutzen möchten.

> **Aktualisieren:** Eine neue Version einfach über die alte installieren. Alle Einstellungen bleiben erhalten. (Gilt ab Version 3.6. Wer eine ältere Testversion von AMY hat, deinstalliert sie bitte einmal vorher.)

---

## Ersteinrichtung

> **Ab 3.7** ist das SETUP in Seiten aufgeteilt: VERBINDUNG, GERÄTE, SPRACHE, GEHIRN, ANZEIGE, ENERGIE, VERHALTEN, HINTERGRUND sowie UPDATES & SICHERUNG. Eine Kachel antippen öffnet die Seite, die Zurück-Taste führt wieder zur Übersicht.

Tippen Sie unten rechts auf **SETUP**.

### 1. Home Assistant verbinden

| Feld | Inhalt | Beispiel |
|---|---|---|
| Adresse | IP-Adresse und Port Ihres Home Assistant | `http://192.168.178.20:8123` |
| Token | Langlebiges Zugriffs-Token | `eyJhbGciOi…` |

**So erstellen Sie das Token:**

1. Home Assistant im Browser öffnen.
2. Unten links auf Ihren **Benutzernamen** (Profil) klicken.
3. Reiter **Sicherheit** öffnen.
4. Ganz unten bei **Langlebige Zugriffs-Tokens** auf **Token erstellen** klicken.
5. Einen Namen vergeben, zum Beispiel `AMY`.
6. Das Token kopieren und in AMY einfügen. Es wird nur einmal angezeigt.

> **Wichtig:** Das Token sollte von einem **Administrator** stammen. Nur dann kann AMY die Räume (Bereiche) Ihrer Geräte lesen.
>
> **Tipp:** Verwenden Sie die IP-Adresse statt `homeassistant.local`. Viele Handys lösen `.local`-Namen nicht zuverlässig auf.

Mit **VERBINDUNG TESTEN** prüfen Sie alles. AMY meldet dann zum Beispiel: `✓ Verbunden. 761 Entitäten, 9 Räume, 1 Wetter, 2 Kalender.`

### 2. Stimme wählen

Unter **STIMME** einen **Charakter** und eine **Stimmenquelle** wählen, dann **STIMME TESTEN**. Mehr dazu unter [Stimmen und Charaktere](#stimmen-und-charaktere).

### 3. Weckwort einschalten (optional)

Unter **WECKWORT** den Haken setzen. Ab jetzt reicht „Amy, …“, solange die App geöffnet ist.

### 4. Gehirn wählen (optional)

Unter **GEHIRN** festlegen, wer freie Fragen beantwortet. Mehr dazu unter [Das Gehirn](#das-gehirn-freie-fragen).

**Fertig.** Sagen Sie zum Test: „Amy, welche Lichter sind an?“

---

## Die Oberfläche

| Nr. | Bereich | Bedeutung |
|---|---|---|
| 1 | **Kopfzeile** | Name, Version, Uhrzeit. Die Chips zeigen: Verbindung zu Home Assistant, Weckwort aktiv, welches Gehirn arbeitet |
| 2 | **Neuronales Netz** | Zeigt, was AMY tut. Antippen startet das Zuhören. Darunter die Leiste **NEURAL CORE** mit Zustand, Kennzahlen und Aktivität |
| 3 | **Gedankenspur** | Die letzten drei Gedanken mit Uhrzeit |
| 4 | **Gespräch** | Ihre letzte Frage (SIE) und AMYs Antwort |
| 5 | **Dock** | Reiter HAUS, INFO, GEIST und SYSTEM |
| 6 | **Bedienleiste** | STATUS · LICHT · **SPRICH** · GERÄTE · SETUP |

### Was das Netz Ihnen zeigt

<p align="center">
  <img src="zustaende.svg" alt="Die vier Zustände des neuronalen Netzes" width="100%">
</p>

| Farbe | Zustand | Was passiert |
|---|---|---|
| Cyan | **Bereit** | AMY wartet, wenige Impulse, ruhiges Leuchten |
| Weiß | **Ich höre** | Die Eingabe-Neuronen links feuern im Takt Ihrer Stimme |
| Violett | **Denke nach** | Aktivitätswellen laufen vom Eingang zur Steuerung, viele Datenströme |
| Orange | **Spreche** | Die Steuerungs-Neuronen rechts pulsieren |
| Grün | **Automation** (ab 3.7) | Ein Ereignis aus Home Assistant oder ein Schaltbefehl: Impulse laufen über die Steuerungs-Neuronen |

**Neural Core 2.0 (ab 3.7):** Das Gehirn ist jetzt räumlich: zwei Großhirnhälften mit Windungen, Schläfenlappen, Kleinhirn und Hirnstamm, leicht schräg von vorne gesehen. Das Netz hat drei Neuronenarten. **Cyan** steht für Eingabe (Sprache und Sensoren), **Weiß** für Verarbeitung und **Violett** für Steuerung (Automationen und Entscheidungen). Lichtimpulse wandern sichtbar von Neuron zu Neuron, kleine Lichtpartikel fließen als Datenströme über die Synapsen. Vorne liegende Neuronen sind größer und heller, hintere dunkler, und die Perspektive wechselt ganz langsam. Die Leiste **NEURAL CORE** unter dem Gehirn zeigt Neuronen, Synapsen, Signale und eine Aktivität in Prozent. Das ist eine Visualisierung, kein echter Auslastungswert der KI.

Während AMY einen Satz verarbeitet, erscheinen an den Neuronen gelbe **Gedanken-Etiketten**, zum Beispiel:

```
HÖRE: „Deckenlampe im Wohnzimmer an“
DECKENLAMPE
WOHNZIMMER
ABSICHT: HAUS / FREIE FRAGE
GERÄT: Deckenlampe
AKTION: ON
```

### Das Dock

| Reiter | Inhalt |
|---|---|
| **HAUS** | Ihre Favoriten (bis zu 12) und eine Lage: Lichter an, offene Türen und Fenster, Bewegung, wer zu Hause ist. Unten **ALLE GERÄTE** |
| **INFO** | Wetter, Müllabfuhr und die anstehenden Termine der nächsten zwei Wochen |
| **GEIST** | Tageschronik des Hausgeists: Uhrzeit, Ereignis, wichtige Momente hell |
| **SYSTEM** | Akku, Temperatur, Gehirn, Timer, Weckwort, Verbindung; wahlweise Hausgeist im Hintergrund, neurale Aktivität und Version |

**Müllabfuhr:** AMY nimmt Sensoren mit Müll, Abfall oder Tonne im Namen, zum Beispiel aus der Integration *Waste Collection Schedule*. Gibt es keine, sucht AMY passende Einträge im Kalender (Restmüll, Gelber Sack, Papier, Biotonne …). Heute und morgen werden orange markiert.

**Anpassen (ab 3.7):** Im SETUP unter **ANZEIGE** legen Sie für jeden Reiter fest, welche Zeilen erscheinen. Beim GEIST wählen Sie, welche Arten von Ereignissen gezeigt werden (Türen, Bewegung, Licht, Medien, Personen, Geräte, Heizung). Sind es mehr Zeilen, als ins Dock passen, wischen Sie darin nach oben und unten. Eine Leiste am rechten Rand zeigt, wo Sie sind.

### Die Tasten

| Taste | Funktion |
|---|---|
| **STATUS** | AMY liest Uhrzeit, Akku und Ihre Favoriten vor |
| **LICHT** | Taschenlampe des Handys an oder aus |
| **SPRICH** | Zuhören starten (auch: Netz antippen) |
| **GERÄTE** | Geräte-Browser mit allen Entitäten |
| **SETUP** | Einstellungen |

---

## Sprachbefehle

Sagen Sie „Amy, …“ (mit Weckwort) oder tippen Sie auf **SPRICH** und sprechen Sie direkt.

<p align="center">
  <img src="ablauf.svg" alt="So verarbeitet AMY einen Satz" width="100%">
</p>

### Allgemein

| Sie sagen | AMY |
|---|---|
| „Wie spät ist es?“ | sagt die Uhrzeit |
| „Status“ / „Lagebericht“ | liest Uhrzeit, Akku und Favoriten vor |
| „Wie voll ist der Akku?“ | sagt den Akkustand |
| „Taschenlampe an“ / „Taschenlampe aus“ | schaltet die Taschenlampe |
| „Sei still“ / „Stopp“ | hört sofort auf zu sprechen |
| „Danke“ | „Stets zu Diensten, Sir.“ |

### Haus steuern

AMY kennt alle Geräte aus Home Assistant mit Namen und Raum.

| Sie sagen | AMY |
|---|---|
| „Deckenlampe an“ | schaltet genau diese Lampe |
| „Licht im Wohnzimmer aus“ | schaltet **alle** Lichter im Wohnzimmer |
| „Alle Lichter aus“ | schaltet alle Lichter aus |
| „Stehlampe im Wohnzimmer an“ | Name und Raum kombiniert |
| „Heizung Bad auf 21 Grad“ | stellt das Thermostat |
| „Rollladen Küche runter“ / „… hoch“ | fährt den Rollladen |
| „Aktiviere Szene Kino“ | startet eine Szene |
| „Wie warm ist es im Schlafzimmer?“ | liest die Temperatur |
| „Luftfeuchtigkeit im Bad“ | liest die Luftfeuchtigkeit |
| „Ist die Haustür offen?“ | sagt den Zustand |
| „Welche Lichter sind an?“ | zählt die eingeschalteten Lichter auf |

> AMY schaltet nur, wenn sie sich sicher ist. Ein ungenaues „Licht an“ ohne Raum gibt sie an das Gehirn weiter, statt blind etwas zu schalten. Schlösser schaltet AMY aus Sicherheitsgründen nicht per Tippen.

### Anzeigen

| Sie sagen | AMY |
|---|---|
| „Zeig mir die Kameras“ | alle Kameras als Livebild |
| „Zeig mir Kamera Wohnzimmer“ | Kameras im Raum oder mit diesem Namen |
| „Zeig mir Kamera 2“ | die zweite Kamera der Liste |
| „Zeig mir die Lampen im Wohnzimmer“ | Lichter mit Dimmer |
| „Zeig mir die Steckdosen“ | Schalter zum Antippen |
| „Zeig mir die Thermostate“ | Thermostate mit − / + |
| „Zeig mir die Rollläden“ | Rollläden mit ▲ ■ ▼ |
| „Zeig mir die Energie“ / „Was verbraucht gerade Strom?“ | Energienetz mit Holo-Haus, Geräten, Akkus und Kosten (ab 3.7) |
| „Zeig mir die Batteriestände“ | dieselbe Karte, Akkus unten |
| „Schließen“ / „Fenster zu“ | schließt das Fenster |

### Wetter, Termine, Hausgeist

| Sie sagen | AMY |
|---|---|
| „Wie wird das Wetter?“ | Wetter von heute |
| „Was steht heute an?“ / „Welche Termine habe ich?“ | Termine heute und morgen |
| „Guten Morgen“ / „Briefing“ | Wetter und Termine zusammen |
| „Hausgeist, was war heute los?“ | Der Hausgeist erzählt den Tag |

### Timer und Gedächtnis

| Sie sagen | AMY |
|---|---|
| „Timer 10 Minuten“ | stellt einen Timer |
| „Erinnere mich in 20 Minuten an die Wäsche“ | Erinnerung mit Text |
| „Stell einen Timer auf eine halbe Stunde“ | versteht auch Wörter |
| „Wie lange läuft der Timer noch?“ | Restzeit |
| „Timer stopp“ | löscht den Timer |
| „Merk dir, dass ich Kaffee schwarz trinke“ | speichert eine Notiz |
| „Was weißt du über mich?“ | liest alle Notizen vor |
| „Vergiss das mit dem Kaffee“ | löscht passende Notizen |
| „Vergiss alles“ | löscht das Gedächtnis |

### Alles andere

Jede andere Frage geht an das **Gehirn**, zum Beispiel „Wie hoch ist der Eiffelturm?“ oder „Erzähl mir einen Witz“.

---

## Kameras und Geräte anzeigen

Auf „Zeig mir …“ öffnet AMY ein Glas-Fenster **direkt im Hauptbild**. Das Netz bleibt darüber sichtbar, und das Weckwort hört weiter zu.

### Kameras

- **Tippen** auf eine Kamera zeigt sie groß, **ZURÜCK** führt zur Übersicht.
- Unten rechts steht, wie das Bild kommt:
  - **LIVE** (rot): echtes Livebild aus Home Assistant
  - **BILD**: etwa ein Standbild pro Sekunde, wenn die Kamera keinen Stream liefert
  - **ALT**: seit 5 Sekunden kein neues Bild
- In der Großansicht pausieren die anderen Kameras, um Datenvolumen zu sparen.

### Bedienkacheln

| Gerät | Bedienung |
|---|---|
| Licht | Kachel antippen = an/aus, Regler = Helligkeit |
| Schalter, Steckdose | Kachel antippen = an/aus |
| Thermostat | − / + ändern die Solltemperatur, angezeigt werden Ist-Temperatur und Modus |
| Rollladen | ▲ hoch · ■ stopp · ▼ runter |

Die Kacheln aktualisieren sich alle 3 Sekunden.

### Geräte-Browser

Die Taste **GERÄTE** (oder **ALLE GERÄTE** im Dock) zeigt alle Entitäten:

- Filter nach **Typ** (Lichter, Schalter, Sensoren, Türen & Fenster, Klima, Rollläden, Szenen …) und **Raum**
- **Suche** nach Namen
- **Antippen** schaltet das Gerät
- **☆** legt bis zu 5 **Favoriten** ins Dock (Reiter HAUS)

---

## Das Gehirn: freie Fragen

Was AMY nicht selbst erledigt, beantwortet das Gehirn. Einstellung unter **SETUP → GEHIRN**.

| Gehirn | Beschreibung |
|---|---|
| **Home Assistant Assist** | Fragen gehen an den Sprachassistenten von Home Assistant. Im Feld **Assist-Agent** kann ein bestimmter Agent eingetragen werden, z. B. `conversation.ollama` oder ein KI-Agent mit eigenem API-Schlüssel. Leer = Standard-Agent. Die genaue ID finden Sie unter *Entwicklerwerkzeuge → Zustände*, Filter `conversation.` |
| **Ollama** | Eine lokale KI im Heimnetz. Adresse z. B. `http://192.168.178.30:11434` und Modell z. B. `llama3.2`. Mit **OLLAMA-MODELLE LADEN** prüfen. Ollama muss mit `OLLAMA_HOST=0.0.0.0` laufen, damit das Handy es erreicht |
| **Aus** | Nur eingebaute Befehle |

Bei Ollama können Sie unter **Persönlichkeit** Wünsche angeben, etwa „etwas frecher, gern mit Filmzitaten“. AMY gibt Ollama außerdem Datum, Uhrzeit, Ihre Notizen und die Lage im Haus mit.

> **Hinweis zu Claude:** Ein Claude-Pro-Abo darf nur in Anthropics eigenen Apps genutzt werden. Wer Claude in AMY möchte, braucht einen eigenen API-Schlüssel, zum Beispiel über einen Home-Assistant-Agenten mit API-Schlüssel.

---

## Stimmen und Charaktere

### Charaktere

| Charakter | Art | Begrüßung |
|---|---|---|
| **Klassisch** | ruhig, tief, trocken | „Guten Abend, Sir. Alle Systeme online.“ |
| **Butler** | älterer Herr, gemessen | „… Ich stehe zu Ihren Diensten.“ |
| **Edwin** | förmlich und präzise | „… Zu Ihren Diensten, wie stets.“ |
| **Flink** | hell und schnell | „… Systeme laufen, Boss.“ |
| **Eigene Einstellung** | Tonhöhe und Tempo frei | — |

Die **Anrede** („Sir“) stellen Sie oben im SETUP ein.

### Stimmenquelle: Handy

Jede auf dem Handy installierte Sprach-Engine erscheint in der Liste, zum Beispiel Google-Sprachausgabe, Samsung TTS, RHVoice oder SherpaTTS (Piper-Stimmen, offline). Mit **WEITERE STIMMEN INSTALLIEREN** öffnen Sie die Android-Einstellungen.

### Stimmenquelle: Home Assistant

AMY spricht mit jeder Sprach-Engine Ihres Home Assistant. Das Audio wird auf dem Handy abgespielt.

1. Stimmenquelle **Home Assistant** wählen.
2. **HA-STIMMEN LADEN** tippen.
3. Engine und Stimme wählen, dann **STIMME TESTEN**.

**Kostenlose Stimmen für Home Assistant:**

| Engine | Art | Empfehlung |
|---|---|---|
| **Piper** (Add-on + Wyoming) | lokal, ohne Internet | Thorsten (klar), Karlsson (tief), Pavoque (sonor). Für die Butler-Stimmen gibt es eigene Knöpfe |
| **Edge TTS** (HACS-Integration) | Cloud, kostenlos, inoffiziell | `de-DE-ConradNeural`, `de-DE-KillianNeural`: sehr natürliche Butler-Stimmen |

> **Edge TTS:** Sie müssen keine Stimmen-ID mehr eintippen. Wählen Sie die Edge-Engine, dann erscheinen die deutschen Neural-Stimmen direkt in der Liste – am natürlichsten klingen *Florian* und *Seraphina (Multilingual)*. Für natürlichen Klang den Charakter **Eigen** wählen, Tonhöhe und Tempo auf 1,0.

| **Google Translate** | Cloud, eingebaut | eine Stimme, eher robotisch |
| **Google AI TTS** | Cloud | gute Qualität, aber mit Tageslimit |

Ist Home Assistant nicht erreichbar, spricht automatisch die Handy-Stimme.

---

## Weckwort

- Einschalten unter **SETUP → WECKWORT**. Das Weckwort selbst ist frei wählbar, Standard ist „Amy“.
- „Amy, wie spät ist es?“ oder nur „Amy“. AMY antwortet „Ja, Sir?“ und hört dann 8 Sekunden ohne Weckwort zu.
- Nach jeder Antwort hört AMY noch **6 Sekunden** weiter, für Nachfragen ohne Weckwort.
- Das Weckwort funktioniert, **solange die App geöffnet ist**. Der Bildschirm bleibt dafür an.
- **Experimentell (ab 3.6): Weckwort bei geschlossener App.** AMY erkennt das Weckwort dabei selbst, ohne Internet und ohne Google. Einrichten im SETUP unter HINTERGRUND:
  1. **WECKWORT ANLERNEN** antippen und nach jedem Ton „Amy“ sagen (dreimal, in ruhiger Umgebung).
  2. **Weckwort auch bei geschlossener App** einschalten.
  3. **SPRECHFENSTER DIREKT ÖFFNEN ERLAUBEN** („Über anderen Apps einblenden“) und **AKKU-OPTIMIERUNG AUSSCHALTEN**.
  Danach: „Amy“ sagen, kurz warten, bis das Sprechfenster erscheint, dann den Befehl sprechen. Reagiert AMY zu oft oder zu selten, die **Empfindlichkeit** ändern oder neu anlernen. Android zeigt dabei den grünen Mikrofon-Punkt; das kostet etwas Akku.
- Der grüne Chip `„AMY“` in der Kopfzeile zeigt, dass das Weckwort aktiv ist.

---

## Gedächtnis

AMY merkt sich Dinge, die Sie ihr sagen. Die Notizen bleiben **nur auf dem Handy** und gehen ausschließlich an Ollama, nie an Home Assistant. Alle Notizen sehen und löschen Sie unter **SETUP → GEDÄCHTNIS**.

---

## Timer und Erinnerungen

- Ein Timer läuft gleichzeitig.
- Er klingelt **auch bei geschlossener App** als Benachrichtigung mit Wecker-Ton.
- Bei offener App sagt AMY: „Erinnerung, Sir: Wäsche.“
- Die Restzeit steht im Dock unter **SYSTEM → TIMER**.

---

## Wetter, Termine und Morgen-Briefing

- Wetter und Kalender findet AMY **automatisch** in Home Assistant. Unter **SETUP** lassen sich bestimmte Entitäten festlegen, z. B. `weather.forecast_home` oder `calendar.privat`.
- Zwischen 5 und 11 Uhr gibt es beim ersten Öffnen am Tag ein **Morgen-Briefing** mit Wetter und Terminen. Abschaltbar unter **SETUP → VERHALTEN**.

---

## Zigbee-Netz anzeigen

Sagen Sie „Amy, zeig mir das Zigbee-Netz“ (auch „Mesh“ oder „Funknetz“). AMY liest die Geräte samt Nachbartabellen aus **ZHA** und zeichnet das Netz im Hauptbild:

- **Mitte:** der Koordinator. **Innerer Ring:** Router (violett). **Äußerer Ring:** Endgeräte, jeweils bei ihrem Router.
- **Linienfarbe** nach Signalqualität (LQI): grün gut (ab 150), gelb mittel (ab 80), rot schwach. Gestrichelte Linien sind Querverbindungen zwischen Routern.
- Schwache oder offline Geräte pulsieren rot bzw. grau.
- **Antippen** zeigt Details: Typ, LQI, über welchen Router, Modell, zuletzt gesehen.
- AMY sagt dazu eine Zusammenfassung an, etwa: „Ihr Zigbee-Netz hat 12 Geräte … Fast alles hängt an Waschmaschine. Ein zweiter Router würde das Netz stabiler machen.“

> Voraussetzung: ZHA und ein Token mit Administrator-Rechten. Zigbee2MQTT wird noch nicht unterstützt.

## Energie und Akkus (ab 3.7)

„Zeig mir die Energie“, „Was verbraucht gerade Strom?“ oder „Zeig mir die Batteriestände“ öffnet das **Energienetz**:

- **Holo-Haus:** ein mitgeliefertes leuchtendes 3D-Hausbild. Vom Zählerkasten am Mast fließt der Strom als laufende Strichlinie zu jedem aktiven Gerät; jedes Gerät und jeder Akku hat seine Plakette an der passenden Stelle im Haus. Ab 50 W wird es orange.
- **Geräteliste:** alle Geräte mit Symbol und Leistung, ausgeschaltete grau.
- **BATTERIEGERÄTE:** alle Akkus in Prozent, der schwächste zuerst, mit „ALLE OK“ oder Anzahl schwacher Akkus.
- **Kennzahlen:** aktive Geräte, größter Verbraucher, Hochrechnung pro Tag und Kosten pro Tag.
- **Live:** alle 5 Sekunden neu. AMY sagt dazu, was gerade läuft und ob ein Akku fast leer ist.

Die Geräte kommen automatisch aus **Powercalc**. Im SETUP unter **ENERGIE** lassen sich eigene Geräte, Mindestleistung, Akkus, Strompreis, eigene Plakettenstellen und auf Wunsch ein **eigenes Hausbild** aus Home Assistant einstellen.

Alle Einzelheiten stehen in [ENERGIE.md](ENERGIE.md).

## Neu in 3.8: Gespräch, Kameras, Tablet und Autoradio

### Gesprächsmodus
Nach jeder Antwort hört AMY ein paar Sekunden weiter zu, ohne Weckwort und ohne erneutes Tippen. Rückfragen beziehen sich auf den letzten Befehl (zwei Minuten lang):

| Sie sagen | AMY versteht |
|---|---|
| „Schalte das Licht im Wohnzimmer an“ | … |
| „Und im Schlafzimmer?“ | Schalte das Licht im Schlafzimmer an |
| „Und wieder aus.“ | Schalte das Licht im Schlafzimmer aus |
| „Wie warm ist es im Bad?“ … „Und in der Küche?“ | Wie warm ist es in der Küche |
| „Mach es etwas wärmer“ | Zuletzt genannte Heizung +0,5 Grad (gibt es nur eine, diese) |
| „Mach das Wohnzimmer 2 Grad kälter“ | Heizung im Wohnzimmer −2 Grad |
| „Heller“ / „Etwas dunkler“ | Zuletzt geschaltete Lampen ±25 % bzw. ±10 % |

Abschalten: SETUP › SPRACHE › GESPRÄCH.

### Mikrofon bleibt an (Weckwort in der App)
Die Android-Spracherkennung beendet sich nach ein paar Sekunden Stille und muss neu starten, deshalb ging das Mikrofon bisher alle paar Sekunden aus und an. Ab 3.8 nutzt AMY bei geöffneter App die eigene Weckwort-Erkennung, sobald das Weckwort angelernt ist (SETUP › HINTERGRUND › WECKWORT ANLERNEN, dreimal „Amy“ sprechen). Das Mikrofon bleibt dann durchgehend an; nach „Amy“ kommt ein kurzer Ton, danach den Befehl sprechen. Abschaltbar mit „Mikrofon bei geöffneter App durchgehend an“.

Gegen Fehlalarme gibt es unter SETUP › HINTERGRUND:

| Einstellung | Wirkung |
|---|---|
| Strenge (5 Stufen) | „Sehr streng“ reagiert nur auf sehr ähnlich gesprochenes „Amy“, „Sehr empfindlich“ auf fast alles. Standard: „Streng“. |
| Mindestlautstärke | „Laut“ ignoriert leisere Geräusche, Fernseher im Hintergrund und Gespräche weiter weg. |
| Nur auf „Amy“ allein reagieren | Lange Sätze, die zufällig ähnlich anfangen, lösen nicht aus. Nach „Amy“ den Ton abwarten. |
| Ton nach dem Weckwort | Kurzer Bestätigungston. |

Reagiert AMY auf ein bestimmtes Wort (z. B. „Test“), dieses unter **FEHLALARM-WÖRTER ANLERNEN** aufnehmen: Klingt etwas mehr nach einem dieser Wörter als nach „Amy“, ignoriert AMY es.

Mit **WECKWORT TESTEN** sehen Sie 15 Sekunden lang für jedes Geräusch, ob AMY es als Weckwort erkennt oder warum nicht (zu leise, zu kurz, zu lang, anderer Klang, klingt nicht wie das Weckwort). So lässt sich die Strenge passend einstellen.

Am meisten hilft neues Anlernen: fünfmal „Amy“, in normaler Lautstärke und aus der Entfernung, aus der Sie später sprechen.

### Sicherheitsabfrage
Bei Garage, Toren, Türöffnern und Schlössern fragt AMY vorher: „Soll ich das Garagentor wirklich öffnen? Ja oder nein.“ Antwort ja: AMY schaltet. Nein oder keine Antwort: abgebrochen. Abschalten: SETUP › VERHALTEN.

### Kamera-Ereignisse
Erkennt eine Kamera eine Person oder Bewegung (z. B. Sensoren „Person Detection“ oder „Motion“ der Tapo-Integration), zeigt AMY ein kleines Standbild unten links neben dem Gehirn und sagt „Person erkannt: Garten.“ bzw. „Bewegung an Kamera Küche.“ Normale Bewegungsmelder (PIR) lösen kein Kamerabild aus. Tippen auf das Bild oder „Zeig mir das Livebild“ / „Wer ist da?“ öffnet den Livestream.

- AMY findet die Kamera über das gemeinsame Gerät in Home Assistant, über den Namen (z. B. „Kamera Küche“ → „Kamera Küche HD Stream“), über die ID (`binary_sensor.tapo_c216_person_detection` → `camera.tapo_c216_…`) oder über den gleichen Raum.
- Gezeigt werden nur die HD-Streams. Einen SD-Stream zeigt AMY nur, wenn eine Kamera keinen anderen Stream hat. Falls nötig, unter SETUP › KAMERAS selbst zuordnen: `binary_sensor.garten_person = camera.garten_hd`.
- Jede Kamera meldet sich höchstens alle 90 Sekunden.
- Unter SETUP › KAMERAS lässt sich für jede Kamera einzeln „Bewegung“ und „Person“ ein- oder ausschalten.
- Bei geschlossener App: Benachrichtigung mit Bild, wenn unter HINTERGRUND der Hausgeist als Benachrichtigung aktiv ist.
- Kameras im Privat-Modus erkennen nichts und melden daher auch nichts.

### Ansichten: Handy, Tablet, Autoradio
Unter SETUP › ANZEIGE › ANSICHT:

- **Automatisch:** Handy im Hochformat, ab 7 Zoll (600 dp) Tablet.
- **Handy:** die bekannte Ansicht im Hochformat, unverändert.
- **Tablet:** Querformat für den Dauerbetrieb, z. B. an der Wand. Links AMY mit Gehirn und Dock, rechts dauerhaft der Energiefluss und die Kameras. Nachts (22–6 Uhr) wird der Bildschirm gedimmt, eine Berührung macht ihn für eine Minute hell.
- **Autoradio:** für Android-Autoradios (Head-Units, z. B. 1024×600 oder 1280×720), nativ ohne Android Auto. Großer Mikrofon-Knopf in der Mitte, links und rechts bis zu sechs große Schnellaktionen, dunkel und kontrastreich. Die Schnellaktionen stehen unter SETUP › ANZEIGE › AUTORADIO, eine pro Zeile:

```
Heizung vorheizen = script.vorheizen
Garage = cover.garagentor
Flurlicht = light.flur
```

Statt `=` geht auch `:`; statt der Entität reicht der Gerätename aus Home Assistant (z. B. `Flurlicht`). Besondere Kacheln: `Kameras Live` zeigt die Kameras (HD) direkt im Autoradio, `Energie` den Energiefluss. Jeder andere Text ohne passendes Gerät wird beim Tippen wie ein gesprochener Befehl ausgeführt, z. B. `Garagentor öffnen` (mit Sicherheitsabfrage). Leer gelassen nimmt AMY die ersten schaltbaren Favoriten. Garage, Tore, Türen und Schlösser brauchen ein zweites Tippen. Ob und wann AMY im Auto genutzt wird, entscheidet jeder selbst: Es gibt keinen Autostart und keine Fahrsperre.

**Unterwegs** verbindet sich AMY wie gewohnt über die *Adresse unterwegs* (Tailscale, eigene Domain oder Nabu Casa) und wechselt automatisch zurück, sobald das Heimnetz erreichbar ist.

### Spracherkennung über Home Assistant
Viele Autoradios haben keine Google-Spracherkennung. Dann kann Home Assistant die Sprache erkennen, z. B. mit dem Whisper-Add-on: unter SETUP › SPRACHE › SPRACHERKENNUNG die Entität eintragen (z. B. `stt.faster_whisper`). AMY nimmt auf, bis Sie eine kurze Pause machen, und schickt den Ton an Home Assistant. Fehlt die Google-Erkennung, nimmt AMY automatisch Home Assistant. Das dauerhafte Weckwort funktioniert dabei nicht, nur Tippen und Rückfragen.

### Hausgeist: offline ist nicht „aus dem Haus“
Tracker aus dem Router (`source_type: router`) gehören zu Geräten, nicht zu Personen. Geht der Fernseher aus, schreibt der Hausgeist „Sony TV ist offline.“ statt „hat das Haus verlassen“ und schickt keine Benachrichtigung. Namen aus MAC-Adressen oder Kennungen wie `tva5a8e638c42a` werden entfernt.

## WLAN-Netz anzeigen (ab 3.6)

„Zeig mir das WLAN“ oder „Wie ist der WLAN-Empfang?“ öffnet eine Netzkarte wie beim Zigbee-Netz. In der Mitte ist der Router, innen sitzen die Mesh-Knoten, außen die verbundenen Geräte. Die Farbe zeigt die Signalstärke: grün ab −70 dBm, gelb bis −82 dBm, rot darunter (seit 3.7; vorher waren die Grenzen −60 und −72 dBm). Meldet der Router statt eines Namens nur eine Adresse, zeigt AMY „Unbenannt (Adresse)“ oder den Namen aus der Entität. Ein Gerät antippen zeigt dBm, Frequenzband und Datenrate. AMY sagt dazu, welche Geräte schwachen Empfang haben.

Voraussetzung ist eine Router-Integration in Home Assistant, die WLAN-Geräte als `device_tracker` mit Signalwert anlegt. Getestet ist das Format von **Huawei Mesh Router** (HACS) mit den Attributen `rssi`, `connected_via` und `interface_type`. Andere Integrationen mit `rssi` oder `signal` funktionieren meist auch.

## Hausgeist

Der Reiter **GEIST** zeigt, was heute im Haus passiert ist. AMY liest dafür das Logbuch von Home Assistant seit Mitternacht und lässt einen kleinen Geist erzählen:

- „Haustür öffnete sich.“ · „Ich spürte Bewegung: Flur.“ · „Kodi Wohnzimmer begann zu spielen.“ · „Alex ist nach Hause gekommen.“
- Erzählt werden Türen und Fenster, Bewegung, Licht, Schalter, Medienplayer, Personen, Rollläden, Schlösser, Heizung und Haushaltsgeräte (Waschmaschine, Airfryer, Kaffeemaschine …).
- Wiederholte Bewegung desselben Melders wird innerhalb von 10 Minuten nur einmal erzählt.
- Wichtige Momente (Haustür, Personen kommen und gehen, Gerät fertig) erscheinen hell.

**Sprachbefehl:** „Hausgeist, was war heute los?“ oder „Was ist heute passiert?“ – AMY erzählt den Tag.

**Spontane Meldungen:** Im SETUP unter *Hausgeist meldet sich bei Ereignissen* einschalten. Dann sagt AMY wichtige Ereignisse sofort an, während die App offen ist.

> **Speichern:** Unten im SETUP sitzt der Knopf **SPEICHERN**. Er sichert alle Einstellungen und kehrt zum Hauptbild zurück. (Beim Verlassen des SETUP wird zusätzlich automatisch gespeichert.)

## Widget, Schnellkachel und Hintergrund (ab 3.6)

- **Sprechfenster:** Widget, Schnellkachel und Weckwort öffnen nicht die ganze App, sondern ein kleines Fenster unten auf dem Bildschirm. AMY hört zu, schaltet, antwortet und schließt es wieder. Für Kameras, Zigbee-Netz, Wetter-Anzeige und Ähnliches öffnet sich das Hauptbild.
- **Widget:** Auf dem Startbildschirm lange drücken, Widgets, **AMY**.
- **Schnellkachel:** In der Statusleiste den Stift antippen und die Kachel **AMY** nach oben ziehen (ab Android 7).
- **Hausgeist als Benachrichtigung:** Im SETUP unter HINTERGRUND einschalten. AMY hält dann eine Live-Verbindung zu Home Assistant und meldet Haustür, Schlösser, Personen und fertige Geräte sofort, auch bei geschlossener App und ausgeschaltetem Bildschirm. Dafür müssen Benachrichtigungen erlaubt und die Akku-Optimierung ausgeschaltet sein; der Status steht im SETUP.
- **Szenen und Skripte:** „Welche Szenen gibt es?“, „Aktiviere Gute Nacht“, „Starte Routine Kino Modus“.

## Updates, Sicherung und Fehlerbericht (ab 3.6)

- **Update:** AMY sucht beim Start höchstens alle 12 Stunden bei GitHub nach einer neuen Version (anonym, abschaltbar) und sagt Bescheid. Auch per Sprache: „Gibt es ein Update?“. Die neue Datei einfach über die alte installieren.
- **Sicherung:** SETUP → SICHERUNG & FEHLERBERICHT → *Einstellungen sichern* legt eine Textdatei an. Das Token ist nur enthalten, wenn du es ausdrücklich ankreuzt. *Einstellungen laden* stellt alles wieder her.
- **Fehlerbericht:** Teilt ein Protokoll der letzten Ereignisse. Adressen, Token und Mailadressen werden vorher entfernt.
- **Einrichtungsassistent:** Erscheint nur beim allerersten Start ohne Home-Assistant-Daten.

## Zugriff von unterwegs (Tailscale)

1. Tailscale-Add-on in Home Assistant und die Tailscale-App auf dem Handy installieren.
2. Im SETUP unter **Adresse zu Hause (WLAN)** die normale Adresse eintragen, z. B. `http://192.168.178.20:8123`.
3. Unter **Adresse unterwegs (Tailscale, optional)** die Tailscale-IP eintragen: `http://100.x.x.x:8123`
4. **VERBINDUNG TESTEN** prüft beide Adressen.

AMY nimmt zu Hause automatisch die WLAN-Adresse und wechselt unterwegs von selbst auf Tailscale – und zurück, sobald das Heimnetz wieder erreichbar ist. Welche gerade aktiv ist, steht im Reiter SYSTEM unter **VERBINDUNG**.

Tailscale muss am Handy verbunden sein (Android: „Always-on VPN“). Die Verbindung ist durch Tailscale verschlüsselt. Achtung: Kamera-Livebilder unterwegs verbrauchen mobile Daten.

## Berechtigungen

| Berechtigung | Wofür | Pflicht? |
|---|---|---|
| Mikrofon | Sprachbefehle, Weckwort | für Sprache |
| Internet | Verbindung zu Home Assistant und Ollama im Heimnetz | ja |
| Vibration | Timer-Benachrichtigung | nein |
| Vordergrunddienst, Start nach Neustart, Vollbild-Benachrichtigung, Wachhalten, Über anderen Apps einblenden, Akku-Optimierung | Nur für die optionalen Hintergrund-Funktionen (Weckwort, Hausgeist, Sprechfenster) | nein |

AMY braucht **keine** Kamera-Berechtigung. Die Taschenlampe läuft ohne Kamerabild.

---

## Datenschutz

- **Keine Cloud, keine Werbung, keine Analyse.**
- AMY spricht nur mit **Ihrem** Home Assistant und, falls gewählt, **Ihrem** Ollama.
- Token, Einstellungen und Gedächtnis bleiben auf dem Handy.
- Die **Spracherkennung** nutzt den Dienst des Handys (meist Google). Mit installiertem **deutschem Offline-Sprachpaket** bleibt sie auf dem Gerät.
- Cloud-Stimmen (Edge TTS, Google) erhalten den vorzulesenden Text. Mit Piper bleibt alles lokal.

---

## Fehlerbehebung

<details>
<summary><b>„App nicht installiert, da sie nicht mit deinem Smartphone kompatibel ist“</b></summary>

Die allererste Testversion war für Android 6 gebaut und wird von neuen Android-Versionen abgelehnt. Ab Version 1.0 (Neubau) und in allen Releases ist das behoben. Bitte die aktuelle APK aus den Releases verwenden.
</details>

<details>
<summary><b>Feld HAUS zeigt OFFLINE oder „Token ungültig“</b></summary>

- Adresse prüfen: `http://` am Anfang, Port `:8123` am Ende.
- IP-Adresse statt `homeassistant.local` verwenden.
- Token neu erstellen und vollständig einfügen.
- Unterwegs: Ist Tailscale am Handy eingeschaltet?
</details>

<details>
<summary><b>AMY findet eine Kamera oder ein Gerät nicht</b></summary>

- Sagen Sie etwas, das sicher nicht passt, z. B. „Zeig mir Kamera Keller“. AMY zählt dann auf, welche Kameras sie kennt, samt Raum.
- Fehlt bei allen der Raum: Das Token ist nicht von einem Administrator, oder den Geräten ist in Home Assistant kein **Bereich** zugeordnet.
- Kurze, eindeutige Namen in Home Assistant helfen der Erkennung sehr.
</details>

<details>
<summary><b>Kamera zeigt nur „BILD“ statt „LIVE“</b></summary>

Die Kamera liefert in Home Assistant keinen MJPEG-Stream (häufig bei Tapo). AMY zeigt dann Standbilder, etwa eins pro Sekunde.
</details>

<details>
<summary><b>Home-Assistant-Stimme: „Audio HTTP 500“</b></summary>

Home Assistant konnte den Ton nicht erzeugen. Häufige Gründe:

- Die gewählte Stimme gehört nicht zur Engine. Stimme leeren oder neu wählen.
- Das Tageslimit ist erreicht (Google AI TTS).
- Den genauen Grund zeigt Home Assistant unter *Einstellungen → System → Protokolle*.
</details>

<details>
<summary><b>Das Weckwort reagiert nicht oder piept</b></summary>

- Ist der Haken unter **SETUP → WECKWORT** gesetzt und das Mikrofon erlaubt?
- Die Android-Spracherkennung startet alle paar Sekunden neu. Auf manchen Handys ist das ein kurzer Piepton.
- Ohne Offline-Sprachpaket braucht die Erkennung Internet.
- „Amy“ wird manchmal als „Emmy“ oder „Ami“ erkannt. Das versteht AMY ebenfalls.
</details>

<details>
<summary><b>Ollama antwortet nicht</b></summary>

- Ollama muss im Netz erreichbar sein: `OLLAMA_HOST=0.0.0.0` setzen und Ollama neu starten.
- Unter **SETUP → OLLAMA-MODELLE LADEN** prüfen, ob die Verbindung steht.
- Große Modelle brauchen auf schwacher Hardware lange. AMY wartet bis zu 2 Minuten.
</details>

---

## Bekannte Grenzen

- Das Weckwort funktioniert nur bei geöffneter App.
- Es läuft immer nur ein Timer gleichzeitig.
- AMY wird nicht über den Google Play Store verteilt.
- Mit der Spracherkennung über Home Assistant gibt es kein dauerhaftes Weckwort, nur Tippen und Rückfragen.
- Tablet- und Autoradio-Ansicht sind neu (3.8). Rückmeldungen mit Gerätemodell und Auflösung helfen sehr.

---

## Danke

Einige Ideen (Weckwort-Ablauf, Gedächtnis, lebendige Anzeige) sind inspiriert von **Project FreeJarvis** von Max Kröner (irgendwasmitIT). Es wurde kein Code daraus übernommen.

Der Stil ist von den KI-Assistenten aus den Iron-Man-Filmen inspiriert. Dieses Projekt ist ein privates Hobbyprojekt und steht in keiner Verbindung zu Marvel.

---

## Lizenz

© 2026 ESPerimente. Alle Rechte vorbehalten.

Die App darf kostenlos heruntergeladen und privat genutzt werden. Verändern, Dekompilieren, Weiterverkaufen oder Veröffentlichen unter anderem Namen ist ohne schriftliche Erlaubnis nicht gestattet. Details in [`LICENSE`](LICENSE).

Änderungen zwischen den Versionen stehen im [`CHANGELOG.md`](CHANGELOG.md).

## ☕ Unterstützen

A.M.Y. ist kostenlos und bleibt ein Feierabendprojekt, in dem viele Stunden stecken.
Wenn sie dir gefällt, freue ich mich über einen Kaffee:
https://revolut.me/ba_83

Freiwillig. AMY ist auch ohne Spende nett zu dir.

– ESPerimente
