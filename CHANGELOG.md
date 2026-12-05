# Änderungen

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
