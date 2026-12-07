# Änderungen

## 3.8
- Normales Update über 3.7: gleicher Paketname und gleicher Schlüssel, alle Einstellungen bleiben.
- **Gesprächsmodus:** Nach jeder Antwort hört AMY ein paar Sekunden weiter zu, auch ohne Weckwort. Rückfragen beziehen sich auf den letzten Befehl: „Schalte das Licht im Wohnzimmer an“ … „Und im Schlafzimmer?“ … „Und wieder aus.“ Abschaltbar unter SETUP › SPRACHE.
- **Wärmer, kälter, heller, dunkler:** „Mach es etwas wärmer“ (+0,5 Grad), „Mach das Wohnzimmer 2 Grad wärmer“, „Heller“ oder „Etwas dunkler“ – für das genannte Gerät oder das zuletzt geschaltete.
- **Kamera-Ereignisse mit Standbild:** Erkennt eine Kamera (z. B. Tapo) eine Person oder Bewegung, zeigt AMY ein kleines Standbild unten links neben dem Gehirn und sagt es an. Tippen oder „Zeig mir das Livebild“ öffnet den Livestream. Bei geschlossener App kommt eine Benachrichtigung mit Bild (über die Hausgeist-Verbindung im Hintergrund). Neue Setup-Seite KAMERAS.
- Kameras: Es werden nur noch die HD-Streams gezeigt (Kamera-Fenster, Tablet, Standbild). AMY findet die Kamera zu einem Sensor jetzt auch über das Gerät in Home Assistant und über den Namen, unabhängig von der Entitäts-ID.
- Kamera-Ereignisse je Kamera einzeln schaltbar: unter SETUP › KAMERAS für jede Kamera „Bewegung“ und „Person“ ein oder aus.
- **Zuverlässigeres Weckwort bei geöffneter App:** Ein Wächter prüft alle paar Sekunden, ob AMY wirklich zuhört, und startet die Erkennung neu, wenn sie hängt oder nach einem Fehler stehen geblieben ist. Nach wiederholten Fehlern wird die Spracherkennung frisch angelegt. Erkennt Android das Weckwort nur im Zwischenergebnis, reagiert AMY trotzdem. Mehr Schreibweisen von „Amy“ (Emi, Ämmi, Aimee …) werden erkannt.
- **Mikrofon bleibt an:** Bei geöffneter App hört AMY mit dem angelernten Weckwort jetzt durchgehend selbst auf „Amy“. Das Mikrofon geht nicht mehr alle paar Sekunden aus und wieder an; die Android-Spracherkennung startet erst nach dem Weckwort (kurzer Ton, dann sprechen). Ohne angelerntes Weckwort bleibt es beim bisherigen Verfahren. Schalter unter SETUP › HINTERGRUND.
- **Weckwort ohne Fehlalarme:** Strengere Prüfung (Lautstärke, Länge, mindestens zwei passende Aufnahmen; Klopfen, Rauschen und lange Sätze werden ausgefiltert). Neue Einstellungen unter SETUP › HINTERGRUND: Strenge in fünf Stufen (Standard „Streng“), Mindestlautstärke (leise, normal, laut), „Nur auf Amy allein reagieren“ und Ton nach dem Weckwort. Anlernen jetzt mit fünf Aufnahmen. AMY prüft zusätzlich den Klangcharakter: Wörter mit Zischlauten wie „Test“ lösen nicht mehr aus (nach neuem Anlernen). Neu: „Fehlalarm-Wörter anlernen“ – drei Wörter wie „Test“ aufnehmen, auf die AMY nicht reagieren soll. Die durchgehende Erkennung startet erst nach neuem Anlernen (vorher bleibt es bei der Android-Erkennung). Neuer Knopf „Weckwort testen“ zeigt 15 Sekunden lang für jedes Geräusch, ob es erkannt oder warum es abgelehnt wurde.
- **Tablet-Ansicht:** Querformat für den Dauerbetrieb. Links AMY, rechts dauerhaft Energiefluss und Kameras; nachts automatisch gedimmt, eine Berührung macht hell.
- Autoradio: zeigt jetzt das Original-Gehirn hinter dem Mikrofon. Schnellaktionen erscheinen sofort nach dem Speichern; erlaubt sind „Name = entity_id“, „Name: entity_id“ oder nur ein Gerätename aus Home Assistant. Kleinere, kompakte Kacheln. „Kameras Live“ öffnet die Kameras aus Home Assistant direkt im Autoradio, „Energie“ den Energiefluss. Andere Texte ohne passendes Gerät (z. B. „Garagentor öffnen“) werden beim Tippen wie gesprochen ausgeführt.
- **Autoradio-Ansicht:** Für Android-Radios im Auto (nativ, ohne Spiegeln). Großer Mikrofon-Knopf in der Mitte, bis zu sechs große Schnellaktionen (frei wählbar, z. B. Heizung vorheizen, Garage, Licht), dunkel und kontrastreich, kaum Text.
- Ansicht unter SETUP › ANZEIGE wählbar: Automatisch, Handy, Tablet oder Autoradio. Die Handy-Ansicht bleibt unverändert.
- Absturzschutz: Die Tablet-Ansicht startet nur auf Geräten ab etwa 7 Zoll, auf dem Handy bleibt AMY in der Handy-Ansicht. Stürzt AMY in einer Querformat-Ansicht beim Start ab, startet sie beim nächsten Mal automatisch in der Handy-Ansicht. Zeichenfehler beenden die App nicht mehr.
- **Sicherheitsabfrage:** Garage, Tore, Türen und Schlösser fragen vor dem Schalten „Ja oder nein?“; im Auto braucht die Kachel ein zweites Tippen. Abschaltbar unter VERHALTEN.
- **Spracherkennung über Home Assistant:** Für Geräte ohne Google-Spracherkennung (viele Autoradios) kann Home Assistant die Sprache erkennen, z. B. mit Whisper. Einstellung unter SETUP › SPRACHE.
- **Hausgeist:** Geräte, die nur offline gehen, haben nicht mehr „das Haus verlassen“. Netzwerkgeräte aus dem Router (Fernseher, Steckdosen …) erscheinen als „ist offline“ bzw. „ist wieder im Netz“ und lösen keine Meldung mehr aus. Namen aus MAC-Adressen oder internen Kennungen werden entfernt.

## 3.7
- Neues Energienetz („Zeig mir die Energie“): mitgeliefertes holografisches 3D-Hausbild mit fließendem Strom vom Zählerkasten zu jedem aktiven Gerät, Plaketten für Leistung und Akkus an den passenden Stellen im Haus, Geräteliste, Batteriegeräte und Kennzahlen (aktive Geräte, größter Verbraucher, Hochrechnung und Kosten pro Tag). Daten aus Powercalc, live alle 5 Sekunden. Im Setup unter ENERGIE anpassbar: Geräteauswahl mit Namen, Mindestleistung, Akkus, Strompreis, eigene Plakettenstellen, eigenes Hausbild aus Home Assistant oder ein aus den Räumen gezeichnetes Haus.
- Gedanken am Gehirn als ruhige Notizen statt orangefarbener Kästen (höchstens drei, seitlich, ohne Überlappung); Sprechen leuchtet jetzt blau statt orange.
- Müllabfuhr: Namen ohne „Waste Collection Schedule“, Abholtermin rechts, nächste Abholung oben.
- Räumliches Gehirn: Großhirnhälften mit Windungen, Stirn-, Schläfen- und Hinterhauptslappen, Kleinhirn und Hirnstamm, mit Perspektive und Tiefe.
- Setup in Seiten aufgeteilt: Verbindung, Geräte, Sprache, Gehirn, Anzeige, Energie, Verhalten, Hintergrund, Updates & Sicherung.
- INFO zeigt die Müllabfuhr (Sensoren oder Kalender) und anstehende Termine der nächsten zwei Wochen.
- Neural Core 2.0: drei Neuronenarten (Eingabe Cyan, Verarbeitung Weiß, Steuerung Violett), sichtbare Lichtimpulse und Datenströme auf den Synapsen, Aktivitätswellen beim Nachdenken, mehr räumliche Tiefe mit ganz langsamem Perspektivwechsel.
- Neuer Zustand „Automation“ (grün): Das Gehirn reagiert auf Ereignisse aus Home Assistant und auf Schaltbefehle.
- Statusleiste NEURAL CORE unter dem Gehirn: Zustand, Neuronen, Synapsen, Signale und visualisierte Aktivität.
- Kacheln anpassbar: Im Setup unter ANZEIGE festlegen, was in HAUS, INFO, GEIST und SYSTEM erscheint. Neue optionale SYSTEM-Zeilen: Hausgeist im Hintergrund, neurale Aktivität, Version.
- Das Dock ist scrollbar: im Feld nach oben und unten wischen, mit Bildlaufleiste.
- Bis zu 12 Favoriten statt 6.
- WLAN-Karte: neue Farbgrenzen (gut ab −70 dBm, mittel bis −82 dBm); Geräte, die nur eine Adresse als Namen melden, heißen „Unbenannt (Adresse)“.
- Korrektur: „Schalte Wohnzimmer Licht an/aus“ schaltet jetzt alle Lichter, die in Home Assistant im Raum Wohnzimmer stehen. Vorher gewannen Geräte, die den Raum nur im Namen tragen (z. B. der Strahler einer Kamera). Kamera-Strahler, Sirenen und Status-LEDs werden bei „Licht im Raum“ nicht mehr mitgeschaltet.
- Korrektur: Geräte haben Vorrang vor Szenen und Skripten. Szenen werden nur noch über ihren Namen gefunden, nicht über Raum oder interne ID („Schalte den Konvektor ein“ startete vorher eine fremde Szene).
- Müllabfuhr auf Deutsch: englische Angaben wie „on Tue, 15.12.2026“ werden zu „Di 15.12.“, „morgen“ oder „Do (in 4 Tagen)“; sortiert nach Abholtag.
- Korrektur: „Schalte das Ambilight ein“ löst nicht mehr gleichnamige Skripte wie „Ambilight aus“ mit aus.

## 3.6
- Normales Update über 3.5: gleicher Paketname und gleicher Schlüssel, alle Einstellungen bleiben.
- Update-Hinweis: AMY fragt bei GitHub nach neuen Versionen (alle 12 Stunden, abschaltbar), auch per Sprache und per Knopf im Setup.
- Fehlerbericht-Knopf: teilt ein bereinigtes Protokoll (ohne Adressen, Token, Mailadressen).
- Einrichtungsassistent beim ersten Start.
- Einstellungen sichern und laden (Datei, Token nur auf Wunsch).
- Widget für den Startbildschirm und Schnellkachel (ab Android 7): ein Tipp öffnet ein kleines Sprechfenster, ohne die ganze App.
- Hausgeist als Benachrichtigung über eine Live-Verbindung zu Home Assistant (funktioniert auch bei ausgeschaltetem Bildschirm).
- Weckwort bei geschlossener App (experimentell, standardmäßig aus): eigene Erkennung auf dem Handy, das Wort wird einmal dreimal vorgesprochen.
- WLAN-Netzkarte („Zeig mir das WLAN“): Router, Mesh-Knoten und Geräte mit Signalstärke aus der Router-Integration.
- Setup zeigt, ob Benachrichtigungen, Akku-Optimierung und Sprechfenster-Erlaubnis passen.
- Szenen und Skripte per Sprache: „Welche Szenen gibt es?“, „Starte Routine …“.

## 3.5
- Neuer Paketname `de.esperimente.amy` und neuer Signaturschlüssel (ESPerimente). Einmalig nötig: Die alte AMY (3.4.1 und älter) bitte deinstallieren, Einstellungen neu eintragen. Ab jetzt wieder normale Updates.

## 3.4
- Natürlichere Sprachausgabe: "20,2 C" wird "20,2 Grad", "Alex +2" wird "Alex und 2 weitere", Prozent, Uhrzeiten, Datum und Einheiten werden ausgeschrieben, GROSSBUCHSTABEN nicht mehr buchstabiert. Der angezeigte Text bleibt unverändert.
- Neues App-Icon mit A.M.Y.-Schriftzug und Neuronennetz (auch als adaptives Icon).

## 3.3
- Neues neuronales Netz: leuchtendes Gehirn mit rund 170 Neuronen, Glühen, Funkeln und leichter 3D-Drehung
- Zweite Adresse für unterwegs (Tailscale) mit automatischer Umschaltung; Anzeige im Reiter SYSTEM
- Edge-TTS-Stimmen direkt auswählbar, ohne ID einzutippen
- Knopf SPEICHERN im Setup
- Funk-Radar entfernt (keine Standort- und Bluetooth-Rechte mehr nötig); neu: Hausgeist mit Tageschronik aus dem Logbuch, Sprachbefehl „Was war heute los?“

## 3.2
- Neu: Zigbee-Netzkarte aus ZHA („Zeig mir das Zigbee-Netz“), mit Signalqualität, Details per Antippen und gesprochener Zusammenfassung
- Dezentere Namensnennung, Schriftzug A.M.Y. in Kopfzeile und Startbild

## 3.1
- Neuer Name: **AMY** (Always Minding Your home), benannt nach der Hündin des Entwicklers
- Neues Standard-Weckwort „Amy“, Verwechslungen wie „Ami“ und „Emmy“ werden mitverstanden
- Neuer Paketname: AMY wird neben der alten Jarvis-App installiert, Einstellungen bitte neu eintragen
- Sprach-Charaktere neutral benannt (Klassisch, Butler, Edwin, Flink), AMY spricht als Assistentin

## 3.0.2
- Kamerasuche nach Name, Raum und Nummer („Zeig mir Kamera 2“)
- Verhörer der Spracherkennung werden toleriert („Wohnzimer“)
- Kein Treffer: AMY zählt auf, welche Kameras sie kennt

## 3.0.1
- „Deckenlampe an“ schaltet nur noch die genannte Lampe statt aller Lampen

## 3.0
- Komplett neues Design: neuronales Netz, Glasflächen, runde Bedienleiste
- Das Netz zeigt live, was AMY denkt, dazu eine Gedankenspur mit Zeitstempel
- Kameras und Geräte als Fenster direkt im Hauptbild, „Schließen“ per Sprache
- Kamerabilder flackern nicht mehr
- Neue Taste GERÄTE, neues Setup-Design

## 2.2
- „Zeig mir die Kameras / Lampen / Schalter / Thermostate / Rollläden“
- Kamera-Livebild (MJPEG) mit Rückfall auf Standbilder
- Bedienkacheln mit Dimmer, Thermostat − / +, Rollladen ▲ ■ ▼

## 2.1
- Stimmen aus Home Assistant (Piper, Edge TTS, Home Assistant Cloud …)
- Butler-Charaktere AMY, Alfred, Edwin, Friday
- Audio wird vollständig geladen, das Format automatisch erkannt (2.1.1)
- Stimmen-ID wird beim Engine-Wechsel geleert (2.1.2)

## 2.0
- Kamera entfernt, lebendiger Kern
- Weckwort, Gehirn (Assist oder Ollama), Gedächtnis, Timer und Erinnerungen

## 1.2
- Voller Zugriff auf alle Entitäten über das Token
- Direkte Sprachsteuerung von Geräten, Geräte-Browser mit Favoriten

## 1.1
- Sprachbefehle, Steuern per Tippen, Wetter und Termine, Funk-Radar

## 1.0
- Erste Version: HUD, Sprachausgabe, Home-Assistant-Werte
