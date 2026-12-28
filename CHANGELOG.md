# Änderungen (Changelog)

Hier steht zu jeder Version, was neu ist und **wo du es am Display findest**.
Die neueste Version steht oben.

Ein Update machst du am Display unter **Einstellungen > Firmware Update > Update**.
Neue Geräte installierst du wie in der [Anleitung](README.md) beschrieben.

---

## v1.1.4

### Raumregelung V2: Fixer Sollwert ohne Ende

Eine feste Temperatur kann jetzt **unbegrenzt** gelten, so wie in der Loxone App. Bisher musstest du immer Datum und Uhrzeit angeben.

**So geht es:**

1. Auf der Kachel der Raumregelung auf die große Temperatur tippen.
2. **Fixer Sollwert** wählen und die Temperatur mit dem Schieber einstellen.
3. **Unbegrenzt** einschalten. Datum und Uhrzeit verschwinden.
4. Auf **OK - Übernehmen** tippen.

Zurück zum Zeitplan geht es an derselben Stelle mit **Nach Zeitplan**.

### Verbessert

* **Farbe der Temperatur:** Die Zahl wird orange, solange geheizt wird, und blau, solange gekühlt wird. Sonst ist sie weiß.
* **Minus und Plus:** Läuft ein fixer Sollwert, ändern die Tasten diesen Wert. Vorher haben sie auf Komfort umgeschaltet.
* **Text auf der Kachel:** Dort steht jetzt „Fixer Sollwert“, mit Ende auch bis wann.
* **Kühlen:** Ein fixer Sollwert mit Ende kann jetzt auch kühlen, wenn deine Anlage das unterstützt.
* **Betriebsart:** Umschalten zwischen Auto, Heizen und Kühlen beendet den unbegrenzten fixen Sollwert nicht mehr.
* **Schieber:** Er beginnt bei der aktuellen Soll-Temperatur und reicht bis höchstens 35 Grad.

---

## v1.1.3

### Eigenes Bild auf der großen Kachel

![Ansicht Eigenes Bild mit Vorschau, QR-Code und Adresse](docs/galerie/img/eigenes-bild.png)

Die große Kachel kann jetzt ein eigenes Bild zeigen, zum Beispiel ein Familienfoto oder ein Firmenlogo. Das Bild dient nur zur Anzeige und hat keine Schaltfunktion.

**So geht es:**

1. Bei einem Layout mit großer Kachel (1, 1+4 oder 1+6) auf der großen Kachel auf **Plus** tippen.
2. Unten auf **Eigenes Bild** tippen.
3. Das Display zeigt links die Vorschau, rechts einen **QR-Code** und darunter eine Adresse, zum Beispiel `http://192.168.1.50/`.
4. Die Hochlade-Seite öffnest du auf einem von zwei Wegen:
   * **Mit dem Handy:** den QR-Code scannen. Das Handy muss dazu im selben Netzwerk wie das Display sein.
   * **Mit dem PC oder Laptop:** die Adresse, die am Display steht, im Webbrowser eingeben.
5. Auf der Seite **1. Bild auswählen** tippen oder klicken und ein Foto oder Bild wählen.
6. Auf **2. Hochladen** tippen oder klicken. Kurz danach erscheint das Bild in der Vorschau am Display.
7. Am Display auf **Übernehmen** tippen. Das Display startet neu und zeigt das Bild auf der großen Kachel.

**Gut zu wissen:**

* Es gibt immer nur **ein** Bild. Ein neues Bild ersetzt das bisherige.
* Wenn du das Bild austauschst, zeigt die Kachel nach dem nächsten Neustart automatisch das neue Bild.
* Die Seite schneidet das Bild selbst quadratisch zu und verkleinert es auf höchstens 480 × 480 Pixel. Auch große Handyfotos gehen also direkt.
* Erlaubt sind PNG und JPG bis 300 KB. Das erledigt die Seite automatisch.
* Löschen kannst du das Bild auf derselben Webseite mit **Löschen**.
* Die Hochlade-Seite läuft nur, solange am Display die Ansicht „Eigenes Bild“ offen ist.

### LAN statt WLAN (nur Waveshare S3 LCD 4.0)

Das Waveshare-Display kann jetzt über einen USB-LAN-Adapter ins Netzwerk, auch mit PoE (Strom über das Netzwerkkabel). Getestet wurde der Adapter InLine 33380J.

**So geht es:**

1. Den Adapter an die USB-Buchse des Displays stecken und das Display starten. Es darf dabei kein PC an der Buchse hängen.
2. Das Display findet den Adapter von selbst und benutzt dann nur noch LAN, WLAN bleibt aus.
3. Beim ersten Mal fragt das Display **LAN Einrichtung**:
   * **Automatisch (DHCP)**, wenn dein Router die Adresse vergibt. Das ist der Normalfall.
   * **Feste IP-Adresse**, wenn du IP, Subnetzmaske, Gateway und DNS selbst eintragen willst.
4. Ändern kannst du das später unter **Einstellungen > LAN-Einstellungen**.

Wenn etwas nicht klappt: Unter **Einstellungen > System-Info** steht, was das Display bei der Suche nach dem Adapter gefunden hat.

Bei den Displays 4848S040 geht LAN aus technischen Gründen nicht.

### Freischalten schon während der Testzeit

Du musst nicht mehr warten, bis die 3 Tage Testzeit vorbei sind.

**So geht es:** Unter **Einstellungen > Freischalten** siehst du Chip-ID und Freigabecode und kannst deinen Zugangscode direkt eingeben. Die Testzeit endet dann sofort und das Gerät ist dauerhaft freigeschaltet. Der Menüpunkt ist nur zu sehen, solange die Testzeit läuft.

### Verbessert

* Das Bild auf dem Display konnte sich bei hoher Last um einige Pixel nach rechts verschieben. Das Display erkennt das jetzt und richtet sich selbst wieder aus.

---

## v1.1.2 (24.12.2026)

### Zwei neue Layouts: 1+4 und 1+6

![Dashboard einrichten mit den Layouts 1+4 und 1+6](docs/galerie/img/kacheln-01.png)

Auf Seite 1 liegt eine große Kachel, auf Seite 2 ein Raster mit 4 oder 6 Kacheln.

**So geht es:**

1. **Einstellungen > Dashboard neu aufbauen**, dann **1+4** oder **1+6** wählen. Achtung: Dabei werden die bisherigen Kachelbelegungen gelöscht.
2. Die Seite wechselst du mit einem langen Wischer über mindestens 2/3 der Breite, am besten von ganz links nach ganz rechts.
3. Unter **Einstellungen > Display-Einstellungen > Kachelseiten** stellst du ein, ob und nach wie vielen Sekunden (10 bis 300) das Display von selbst zur großen Kachel zurückspringt.

### Verbessert

* Der Energiefluss-Monitor geht jetzt auch auf der großen Kachel der neuen Layouts.
* Das Display kann mehr Werte vom Miniserver gleichzeitig empfangen (128 statt 96).
* Rund 55 KB mehr freier Arbeitsspeicher. Das macht die Verbindung stabiler.

---

## v1.1.1 (08.12.2026)

### Klare Hinweise bei Verbindungsproblemen

Wenn eine Einstellung am Miniserver die Verbindung verhindert, zeigt das Display jetzt, **was** los ist und **was du in der Loxone Config einstellen musst**. Das gilt zum Beispiel für ein falsches Passwort, einen nicht erreichbaren Miniserver, Probleme mit dem Zertifikat, fehlende Rechte, fehlenden FTP-Zugriff oder wenn alle Verbindungsplätze am Miniserver belegt sind.

Unter **Einstellungen** siehst du jetzt auch, ob das Display per HTTP oder HTTPS mit dem Miniserver verbunden ist.

### Verbessert

* Ein Absturz bei der Anmeldung am Miniserver, der bei einigen Kunden mit v1.1.0 auftrat, ist behoben.
* Deutlich mehr freier Arbeitsspeicher, jetzt etwa 80 bis 100 KB.

---

## v1.1.0 (27.11.2026)

### Sichere Verbindung per HTTPS

Das Display erkennt selbst, ob dein Miniserver eine sichere Verbindung verlangt, und verbindet sich dann automatisch per HTTPS und WSS. Du musst nichts einstellen.

---

## v1.0.9 (20.11.2026)

### Neu: Audioserver (AudioZoneV2)

* Abspielen, Pause, Lautstärke, Spulen, Zufällig und Wiederholen
* „Jetzt läuft“ mit Titel, Interpret, Album, Fortschritt und Cover
* Favoriten der Zone und ein Medien-Browser für Bibliothek, Playlisten und Warteschlange

### Neu: Türsprechanlage (IntercomV2)

* Kamerabild auf der Kachel, Stummschalten und Ansagen
* Bis zu 3 Türöffner, jeweils mit Rückfrage vor dem Öffnen

**So geht es:** Auf einer freien Kachel auf **Plus** tippen, den Raum wählen und das Audio- oder Intercom-Element auswählen.

---

## v1.0.8 (18.11.2026)

### Lichtsteuerung: Farben

* Farbseite wie in der Loxone-App mit Lieblingsfarben, Kelvin-Knopf und Stern
* Farbwechsler mit gespeicherten Farbwechseln (Favoriten)
* Tageslichtsteuerung
* Änderungen aus der Loxone-App erscheinen sofort auch am Display

---

## v1.0.7 (17.11.2026)

### Lichtsteuerung (LightControllerV2)

* Neues Fenster mit Master-Regler und Stimmungen, auch mehrere Stimmungen gemischt
* Jeder Lichtkreis lässt sich einzeln steuern

**So geht es:** Auf der Kachel der Lichtsteuerung auf das Symbol tippen.

---

## v1.0.6 (01.11.2026)

* Das Datum kommt jetzt vom Miniserver statt vom Tag, an dem die Firmware gebaut wurde.
* Die Uhrzeit wird täglich um 23:00 Uhr mit dem Miniserver abgeglichen.
* Raumregler V1: Timer-Dauer in Minuten statt Sekunden.
* Raumregler V2: Plus und Minus wie in der Loxone-App, also Komfort bis Mitternacht sowie Heizen und Kühlen in Schritten von 0,5 Grad.
* Ein Fehler beim Update ist behoben.
