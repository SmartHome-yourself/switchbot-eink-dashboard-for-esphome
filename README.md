# SwitchBot E-Ink Dashboard mit ESPHome

![Titelbild](images/titelbild.jpg)

Lokale Firmware für das umgebaute SwitchBot E-Ink Dashboard: Die originale Steuerplatine wird durch ein Waveshare ESP32 E-Paper Driver Board (Rev 3) ersetzt, das Display, Akku, Frontlicht und Touch-Tasten des Geräts laufen danach über ESPHome und Home Assistant – ohne SwitchBot-Hub und ohne Cloud.

## ✅ Funktionen

- Anzeige auf dem originalen 7,5″-E-Paper (800 × 480) mit Uhrzeit, Datum, Akkustand und letzter Tastenaktion
- Vier originale Touch-Tasten als Binary-Sensoren in Home Assistant
- Taste 4 (Blau) weckt das Gerät aus dem Deep Sleep
- Taste 3 (Weiß) schaltet das Frontlicht um; automatisches Ausschalten nach 5 s
- Akkuspannung und Akkustand in Prozent
- Deep Sleep mit 30-Minuten-Zyklus
- Nachtruhe von 23:00 bis 06:00 Uhr, Aufwecken per Taste 4 bleibt jederzeit möglich
- 90-s-OTA-Fenster nur nach Wecken per Taste 4 oder nach einem Neustart (spart Akku)
- Aufwach-Ursache wird ins Log geschrieben

## 🔧 Hardware

| Komponente | Details |
|---|---|
| **Gerät** | SwitchBot E-Ink Dashboard (Wetterstation & Familienkalender) |
| **Weiterverwendet** | Gehäuse, 7,5″-E-Ink-Display (`OPM075B`), 5000-mAh-LiPo (`JS 656090`), 4-Kanal-Touch-Leiste, LED-Frontlicht |
| **Entfernt** | Originale Hauptplatine `WeatherStation_MB_V07` |
| **Neuer Controller** | [Waveshare ESP32 E-Paper Driver Board (Rev 3)](https://link.amazon/B08Tp19Kf) |
| **Lademodul** | [TP4056 USB-C](https://link.amazon/B0deZLeiq) (`HW-373`) mit Schutzschaltung (`OUT+` / `B+` / `B-`) |
| **Frontlicht-Treiber** | [NPN-Transistor BC337](https://link.amazon/B0g4I2tDp) mit 180–220 Ω Basiswiderstand |
| **Kleinteile** | Flexible Litze (AWG 26–28), Schrumpfschlauch, Heißkleber |

### Schalterstellungen am Waveshare Driver Board (Rev 3)

| Schalter | Stellung |
|---|---|
| Display-Konfiguration (`A / B`) | **B** (in Stellung A: blasse Bilder, Kontrastverlust, Refresh-Timeouts) |
| Betrieb (`ON / OFF`, auch `1 / 2` bzw. `ON KE`) | **ON** |

### GPIO-Belegung (ESP32)

| GPIO | Angeschlossen | Hinweis |
|---|---|---|
| GPIO4 | Touch-Taste 2 (Gelb) | Aktiv LOW (`INPUT_PULLUP`, `inverted: true`) |
| GPIO13 | Display SPI CLK | Auf dem Waveshare-Board fest verdrahtet |
| GPIO14 | Display SPI MOSI | Auf dem Waveshare-Board fest verdrahtet |
| GPIO15 | Display SPI CS | Auf dem Waveshare-Board fest verdrahtet |
| GPIO16 | Touch-Taste 1 (Grün) | Aktiv LOW |
| GPIO17 | Frontlicht (PWM) | Über 180–220 Ω an die BC337-Basis |
| GPIO25 | Display BUSY | `inverted: true` |
| GPIO26 | Display RST | – |
| GPIO27 | Display DC | – |
| GPIO32 | Touch-Taste 4 (Blau) | Einziger Weck-Pin (`esp32_ext1_wakeup`, `ALL_LOW`) |
| GPIO33 | Touch-Taste 3 (Weiß) | Frontlicht umschalten |
| GPIO34 | Akkuspannung (ADC1) | Spannungsteiler, Faktor `1.994` |

## 🔌 Anschluss

- **Akku:** Plus an `B+`, Minus an `B-` des TP4056.
- **Versorgung:** Von `OUT+` und `B-` (GND) zum Driver Board und zum Pluspol des Frontlichts.
- **Touch-Leiste:** Versorgung über 3V3 und GND des ESP32; im Ruhezustand HIGH, bei Berührung LOW.
- **Frontlicht (BC337, flache Seite mit Beschriftung zum Betrachter):**
  - links: GND (`B-` / ESP32-GND)
  - Mitte (Basis): über 180–220 Ω an GPIO17
  - rechts: Minus der Frontlicht-LED-Leiste
  - Plus der LED-Leiste: direkt an `OUT+`

![Verdrahtung](images/verdrahtung-detail.jpg)

*Verdrahtung im geöffneten Gehäuse: Display-Flachbandkabel über den Adapter am Waveshare-Board, rechts der BC337 für das Frontlicht.*

## 💻 Installation

1. [ESPHome](https://esphome.io) installieren.
2. [`epaper.yaml`](epaper.yaml) in das ESPHome-Konfigurationsverzeichnis kopieren.
3. [`secrets-example.yaml`](secrets-example.yaml) als `secrets.yaml` in dasselbe Verzeichnis kopieren und die eigenen Werte eintragen:

```yaml
wifi_ssid: "DEIN_WLAN_NAME"
wifi_password: "DEIN_WLAN_PASSWORT"
ap_password: "DEIN_AP_PASSWORT"
```

4. Bei Bedarf die `substitutions` oben in `epaper.yaml` anpassen:

| Variable | Beschreibung | Standard |
|---|---|---|
| `name` | Gerätename (Hostname) | `epaper-dashboard` |
| `friendly_name` | Anzeigename | `E-Paper Dashboard` |
| `timezone` | Zeitzone für Uhrzeit, Datum und Nachtruhe | `Europe/Berlin` |
| `battery_calibration` | Faktor des Spannungsteilers für die Akkumessung | `1.994` |

5. Netzwerk: Standardmäßig bezieht das Gerät seine IP per **DHCP**. Für eine feste IP den auskommentierten `manual_ip`-Block in `epaper.yaml` aktivieren und die Platzhalter ersetzen. Optional kann dort auch ein lokaler NTP-Server eingetragen werden.
6. Konfiguration prüfen und kompilieren:

```bash
esphome config epaper.yaml
esphome compile epaper.yaml
```

7. Firmware mit ESPHome auf das Driver Board übertragen (erstes Flashen per USB, danach per OTA). Für OTA muss das 90-s-OTA-Fenster aktiv sein, also das Gerät per Taste 4 wecken oder neu starten.
8. Gerät in Home Assistant über die ESPHome-Integration hinzufügen.

→ [ESPHome Secrets Guide](https://esphome.io/guides/secrets.html)

### Entitäten in Home Assistant

- `Touch Taste 1 (Gruen)`, `Touch Taste 2 (Gelb)`, `Touch Taste 3 (Weiss)`, `Touch Taste 4 (Blau)`
- `Akkuspannung`, `Akkustand`
- `LED-Leiste` (Frontlicht)

![Fertiges Dashboard](images/dashboard-fertig.jpg)

*Das umgebaute Dashboard im Betrieb mit Akkustand, Uhrzeit und Datum.*

## ⚠️ Hinweise

- **Touch-Leiste verpolt beschriftet:** Am Kabelbaum ist Rot = GND und Schwarz = +3,3 V. Vor dem Anlöten die Beschriftung bzw. Leiterbahn prüfen.
- **BC337 mit vertauschten Beinchen:** Bei manchen Exemplaren sind Kollektor und Emitter vertauscht. Bleibt das Frontlicht dunkel, die Belegung oben prüfen.
- **BC337 schaltet bei 3,3 V nicht voll durch** (ca. 1,54 V Spannungsabfall). Für die kurze Beleuchtung unkritisch; Alternative: Logic-Level-N-MOSFET (z. B. AO3400).
- **Display-Timeouts (`Timeout while displaying image!`):** `busy_pin` GPIO25 muss `inverted: true` haben.
- **Sofortiges Aufwachen aus dem Deep Sleep:** `wakeup_pin` (EXT0) kollidiert mit den aktiven Touch-ICs; deshalb `esp32_ext1_wakeup` mit `ALL_LOW` an GPIO32.
- **Strapping-Pins** (GPIO0, GPIO2, GPIO12, GPIO15) nicht für Taster verwenden.
- **TP4056 mit USB-C ohne CC-Widerstände:** USB-C-Netzteile liefern dann keine 5 V; ein USB-A-auf-USB-C-Kabel funktioniert.
- **Akku-Laufzeit:** Im ersten Dauertest (30-Minuten-Takt, 90 s OTA-Fenster nach jedem Aufwachen) rund 26 Tage; mit bedingtem OTA-Fenster und Nachtruhe deutlich länger.

## 🌐 Links

- [Ausführliche Anleitung im Blog-Beitrag](https://www.smarthomeyourself.de/blog/switchbot-e-ink-dashboard-gehackt-raus-aus-der-cloud-rein-in-home-assistant-mit-esphome)
- [SmartHome yourself](https://www.smarthomeyourself.de)
- [ESPHome](https://esphome.io)

## 📄 Lizenz

MIT License – siehe [LICENSE](LICENSE).
