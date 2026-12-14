# SwitchBot E-Ink Dashboard mit ESPHome

SwitchBot E-Ink Dashboard gehackt: Raus aus der Cloud, rein in Home Assistant mit ESPHome!

![Titelbild](images/titelbild.jpg)

Das [SwitchBot E-Ink Dashboard](https://link.amazon/B02SF8GlW) (Wetterstation & Familienkalender) bringt ein schickes Gehäuse, ein großes 7,5-Zoll-E-Ink-Display, ein integriertes Frontlicht, Touch-Tasten und einen 5000-mAh-Lithiumakku mit USB-C-Anschluss mit. Ohne SwitchBot-Hub und die herstellereigene Cloud geht allerdings fast nichts.

Bei diesem Umbau bleibt die Hardware erhalten, nur die Steuerung wird getauscht: Die originale Hauptplatine (`WeatherStation_MB_V07`) wird entfernt und durch ein [Waveshare ESP32 Driver Board (Rev 3)](https://link.amazon/B0dh3msll) samt [TP4056 USB-C Lademodul](https://link.amazon/B0deZLeiq) ersetzt. Das originale 7,5″-E-Ink-Panel, der 5000-mAh-Akku, das Frontlicht und die vier kapazitiven Touch-Tasten bleiben komplett erhalten und laufen jetzt lokal über ESPHome und Home Assistant.

![Originalplatine und Dashboard](images/originalplatine-und-dashboard.jpg)

*Befreit vom Cloud-Zwang: Die ausgebaute SwitchBot-Originalplatine (`WeatherStation_MB_V07`) liegt auf dem nun lokal gesteuerten Home-Assistant-Dashboard.*

## Anleitung

Die ausführliche Anleitung zum Projekt gibt's im Blog-Beitrag:
https://www.smarthomeyourself.de/blog/switchbot-e-ink-dashboard-gehackt-raus-aus-der-cloud-rein-in-home-assistant-mit-esphome

## Hardware

**Aus dem SwitchBot-Panel weiterverwendet:**
- Gehäuse
- originales 7,5″-E-Ink-Display (`OPM075B`)
- 5000-mAh-LiPo-Akku (`JS 656090`)
- 4-Kanal-Touch-Leiste
- integriertes LED-Frontlicht

**Neu verbaut (als Ersatz für die originale SwitchBot-Steuerplatine):**
- [Waveshare ESP32 E-Paper Driver Board (Rev 3)](https://link.amazon/B08Tp19Kf) als neuer Hauptcontroller
- [TP4056 USB-C Lademodul](https://link.amazon/B0deZLeiq) (`HW-373`) mit Schutzschaltung (`OUT+` / `B+` / `B-`), da die Ladeelektronik zuvor mit auf der originalen Platine saß
- [NPN-Transistor BC337](https://link.amazon/B0g4I2tDp) samt 180–220 Ω Vorwiderstand, um das integrierte Frontlicht über GPIO17 zu schalten
- Dünne flexible Litze (AWG 26–28), Schrumpfschlauch und Heißkleber zur vibrationssicheren Fixierung im Gehäuse


![Umbau Innenansicht](images/umbau-innenansicht.jpg)

*Blick ins geöffnete Gehäuse nach dem Umbau: In der Mitte sitzt das Waveshare ESP32 Driver Board (Rev 3), oben links das TP4056 USB-C-Lademodul, unten die weiße Touch-Leiste und der 5000-mAh-LiPo-Akku.*

### Schalterstellungen am Waveshare Driver Board (Rev 3)

- **Display-Konfigurationsschalter (`A / B`):** Muss zwingend fest auf Position **B** stehen. In Stellung A arbeitet die interne Ladungspumpe für die E-Paper-Hochspannung mit falschen Parametern, was zu blassen Bildern, Kontrastverlust und Refresh-Timeouts führt.
- **Betriebsschalter (`ON / OFF`):** Steht auf **ON** (auf der Platine als `1 / 2` bzw. `ON KE` beschriftet), damit das Board über die angeschlossene 5-V-/Akku-Versorgung aktiv bleibt.

![Verdrahtung Detail](images/verdrahtung-detail.jpg)

*Detailansicht der Verdrahtung: Das originale 7,5″-Display-Flachbandkabel läuft über den Adapter an das Waveshare-Board (Wahlschalter fest auf Position B), rechts daneben sitzt der BC337-Transistor samt Basiswiderstand für das Frontlicht.*

## Pinbelegung (ESP32)

Bei der Verdrahtung eines ESP32 im Deep-Sleep-Betrieb entscheidet die richtige Pin-Wahl über Erfolg oder dauerhafte Boot-Loops. Strapping-Pins (GPIO0, GPIO2, GPIO12, GPIO15) müssen für externe Taster konsequent gemieden werden.

| ESP32 Pin | Angeschlossenes Bauteil | Logik / Besonderheit |
| --- | --- | --- |
| GPIO4 | Touch-Taste 2 (Gelb) | Aktiv LOW (`INPUT_PULLUP`, `inverted: true`) |
| GPIO13 | Display SPI CLK | Fest auf dem Waveshare-Board verdrahtet |
| GPIO14 | Display SPI MOSI | Fest auf dem Waveshare-Board verdrahtet |
| GPIO15 | Display SPI CS | Fest auf dem Waveshare-Board verdrahtet |
| GPIO16 | Touch-Taste 1 (Grün) | Aktiv LOW (bewusst weg von Strapping-Pins gelegt) |
| GPIO17 | Frontlicht LED-Leiste (PWM) | Über 180–220 Ω Widerstand an Transistor-Basis (GPIO5 belegt) |
| GPIO25 | Display BUSY | Zwingend `inverted: true` in ESPHome setzen |
| GPIO26 | Display RST (Reset) | Hardware-Reset des Panels |
| GPIO27 | Display DC | Umschaltung Daten / Befehle |
| GPIO32 | Touch-Taste 4 (Blau) | Einziger Weck-Pin über RTC-Controller (`EXT1`, `ALL_LOW`) |
| GPIO33 | Touch-Taste 3 (Weiß) | Schaltet das Frontlicht um (Toggle, 5 s Auto-Off) |
| GPIO34 | Akkuspannung (ADC1) | Spannungsteiler mit Faktor `1.994` kalibriert |

### Stromversorgung & Touch-Leiste anschließen

- **Akku & Lademodul:** Der vorhandene 5000-mAh-LiPo wird mit Plus an `B+` und Minus an `B-` des TP4056-Lademoduls angeschlossen. Vom Ausgang `OUT+` und `B-` (GND) geht die Versorgung an das ESP32 Driver Board sowie an den Pluspol des Frontlichts.
- **Touch-Sensoren (Achtung, vertauschte Kabelfarben!):** Die 4-Kanal-Touch-Leiste wird direkt vom 3V3-Pin und GND des ESP32 versorgt. Im Ruhezustand liegen 3,3 V (HIGH) an, bei Berührung zieht der jeweilige Kanal den GPIO auf 0 V (LOW).

> **Wichtiger Warnhinweis zur Touch-Leiste:** SwitchBot hat am Kabelbaum der Touch-Platine die Aderfarben genau umgekehrt zum Standard belegt: **Rot ist hier Minus (GND) und Schwarz ist Plus (+3,3 V)!** Vor dem Anlöten unbedingt auf die Beschriftung bzw. Leiterbahn achten und nicht blind nach Kabelfarbe verdrahten – sonst wird die Sensorplatine verpolt.

### Frontlicht über den BC337-Transistor schalten

Da ein ESP32-GPIO nicht genug Strom für die LED-Leiste des Frontlichts liefern kann, übernimmt ein NPN-Transistor (BC337) das Schalten gegen Masse.

> **Praxis-Tipp aus der Fehlersuche:** Nicht jeder BC337 hält sich an das Standard-Datenblatt. Bei dem hier verbauten Exemplar waren Kollektor und Emitter vertauscht. Falls das Frontlicht trotz korrekter Software dunkel bleibt, hilft diese geprüfte Belegung:
> - Linkes Beinchen (flache Seite mit Beschriftung zeigt zu dir): Direkt an GND (`B-` / ESP32-GND)
> - Mittleres Beinchen (Basis): Über den 180–220 Ω Widerstand an GPIO17
> - Rechtes Beinchen: An Minus (-) der Frontlicht-LED-Leiste
> - Plus (+) der LED-Leiste: Direkt an OUT+ des Lademoduls (volle Akkuspannung, ohne zusätzlichen Vorwiderstand in Reihe)

## Stolperfallen beim Umbau

- **Wahlschalter auf dem Driver Board:** Der kleine Schiebeschalter auf der Waveshare-Platine muss zwingend auf B stehen, sonst arbeitet das E-Paper-Panel nicht sauber.
- **Display-Timeouts (`Timeout while displaying image!`):** Liegt am Busy-Pegel des Panels. Mit `busy_pin` auf GPIO25 und `inverted: true` erkennt der Treiber das Ende des Refreshs sofort, und die Wartezeit nach dem Zeichnen kann auf 5 Sekunden reduziert werden.
- **Sofortiges Aufwachen aus dem Deep Sleep:** Mit `wakeup_pin` (EXT0) aktiviert ESPHome interne Pin-Hold-Zustände, die mit aktiven Touch-ICs kollidieren. Die Lösung ist `esp32_ext1_wakeup` im Modus `ALL_LOW` an GPIO32, kombiniert mit einer kurzen Warteschleife vor dem Einschlafen, bis der Finger wieder von der Taste genommen wurde.
- **TP4056 USB-C ohne CC-Widerstände:** Viele einfache TP4056-Ladeplatinen mit USB-C-Buchse haben keine 5,1-kΩ-Pulldown-Widerstände an den CC-Pins. USB-C-auf-USB-C-Netzteile geben dann keine 5 V frei. Mit einem klassischen USB-A-auf-USB-C-Kabel lädt der Akku.
- **Transistor-Sättigung beim Frontlicht:** Bei 3,3 V Steuerspannung schaltet ein BC337 nicht komplett durch (ca. 1,54 V Spannungsabfall). Für die 5-Sekunden-Beleuchtung ist das unkritisch. Alternativ kann der BC337 1:1 gegen einen Logic-Level N-Kanal-MOSFET (z. B. AO3400) getauscht werden.
- **Verpolte Aderfarben an der Touch-Leiste:** GND liegt auf der roten Ader, 3,3 V (+) auf der schwarzen Ader.

## Laufzeit-Optimierung

Im ersten Dauertest mit festem 30-Minuten-Takt und einem 90-sekündigen OTA-Wartungsfenster nach jedem Aufwachen hielt der 5000-mAh-Akku rund 26 Tage durch. Mit zwei Kniffen in der YAML-Konfiguration lässt sich die Laufzeit deutlich strecken:

- **OTA-Fenster nur auf Tastendruck:** Nach einem regulären Timer-Wakeup (`ESP_SLEEP_WAKEUP_TIMER`) aktualisiert der ESP32 nur kurz das Display und schläft nach wenigen Sekunden wieder. Nur wenn das Dashboard per Taste 4 (`ESP_SLEEP_WAKEUP_EXT1`) geweckt oder neu gestartet wird, bleibt das 90-Sekunden-Fenster aktiv.
- **Automatische Nachtruhe (23:00 – 06:00 Uhr):** Zwischen 23:00 und 05:59 Uhr schläft der ESP32 bis 06:00 Uhr durch (bis zu 7 Stunden) und lässt sich über Taste 4 auch nachts jederzeit aufwecken.

![Dashboard fertig](images/dashboard-fertig.jpg)

*Fertig montiert und wieder im Einsatz: Das Dashboard läuft lokal über ESPHome, zeigt die kalibrierte Akkuspannung (hier beim Wiederaufladen bei 18 % / 3,46 V) und reagiert unten auf die vier originalen Touch-Tasten.*

## Firmware

Die komplette ESPHome-Konfiguration liegt in [`epaper.yaml`](epaper.yaml) und ist wortgetreu aus dem Blog-Beitrag übernommen.

### WiFi / Secrets

Die WLAN-Zugangsdaten stehen in der YAML nur als `!secret`-Platzhalter. Kopiere [`secrets-example.yaml`](secrets-example.yaml) nach `secrets.yaml` und trage deine Werte ein:

```yaml
wifi_ssid: "DEIN_WLAN_NAME"
wifi_password: "DEIN_WLAN_PASSWORT"
```

→ [ESPHome Secrets Guide](https://esphome.io/guides/secrets.html)

### Vor dem Flashen anpassen

- **Feste IP:** Die YAML setzt eine feste IP (`manual_ip`) auf `192.168.178.159` mit Gateway `192.168.178.1`. Diese Werte bitte an das eigene Netzwerk anpassen oder den Block entfernen.
- **Fallback-Hotspot:** Das Passwort des AP (`pw_eingeben`) ist ein Platzhalter und sollte durch ein eigenes Passwort ersetzt werden.
- **Zeitserver:** Als erster SNTP-Server ist `192.168.178.1` eingetragen.

### Flashen

Der Blog-Beitrag beschreibt das Flashen nicht im Detail. Grundsätzlich wird die Konfiguration mit [ESPHome](https://esphome.io) kompiliert und auf das Waveshare ESP32 Driver Board übertragen. Spätere Updates gehen per OTA; das 90-Sekunden-OTA-Fenster ist nur nach einem Wecken per Taste 4 oder nach einem Neustart aktiv.

## Integration in Home Assistant

Das Dashboard läuft lokal über ESPHome und wird über die ESPHome-API (`api:`) in Home Assistant eingebunden. Der Beitrag beschreibt die Einbindung selbst nicht im Detail. Das Gerät stellt diese Entitäten bereit:

- `Touch Taste 1 (Gruen)`, `Touch Taste 2 (Gelb)`, `Touch Taste 3 (Weiss)`, `Touch Taste 4 (Blau)`
- `Akkuspannung` und `Akkustand`
- `LED-Leiste` (Frontlicht, schaltet sich nach 5 s automatisch aus; Taste 3 schaltet es um)

## Links

- [Blog-Beitrag: SwitchBot E-Ink Dashboard gehackt](https://www.smarthomeyourself.de/blog/switchbot-e-ink-dashboard-gehackt-raus-aus-der-cloud-rein-in-home-assistant-mit-esphome)
- [SmartHome yourself](https://www.smarthomeyourself.de)
- [ESPHome](https://esphome.io)

## Lizenz

MIT License – siehe [LICENSE](LICENSE).
