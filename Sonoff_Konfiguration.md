Um den Sonoff mit dem WLAN sowie dem Smarthome-System zu verbinden, muss man den Konfigurationsmodus starten.

**Tipp:**
Es empfiehlt sich, zunächst die Vorbereitungen am Smarthome-System vorzunehmen (HomeMatic oder Loxone), um alle Konfigurationsparameter im Sonoff festlegen zu können.

Beim Anlegen der Spannung an den Sonoff blinkt die LED ca. 4 Sekunden lang schnell.

Wird während dieser Zeit der Taster gedrückt, wechselt die LED zu einem dauerhaften Leuchten.

Der Konfigurationsmodus ist jetzt aktiv.

Am PC/Notebook sucht man nun nach neuen WLAN-Netzen. Es taucht ein neues WLAN namens `Sonoff-xx:xx:xx:xx:xx:xx` auf, mit dem man sich verbindet.

Im Normalfall erfolgt die Verbindung ohne Passwort. Sollte wider Erwarten ein Passwort verlangt werden, bitte hiermit versuchen [#50](https://github.com/jp112sdl/SonoffHMLOX/issues/50).

Nach kurzer Zeit öffnet sich automatisch die Seite des Konfigurationsportals (geschieht dies nicht nach ca. 10...15 Sekunden, so ist im Browser die Seite http://192.168.4.1 manuell aufzurufen).

Auf der Konfigurationsseite sind folgende Angaben zu machen (je nach Modell und Smarthome-System):
  - **SSID** (kann auch oben angeklickt werden)
  - **WLAN**-Sicherheitsschlüssel
  - **Sonoff Modell**
    - bei Verwendung des Sonoff **SV** ist **Switch/S20** auszuwählen
    - zusätzliche Option bei "**Sonoff POW**":
      - **Messintervall** (wie häufig (Sekunden) sollen die Leistungswerte ans Smarthome übertragen werden)
      - **Variable für Leistung** (HomeMatic: Name der Systemvariable [Typ: Zahl] für die Leistung, darf **nicht** identisch wie der **Sonoff Gerätename** sein)
      - **Variable für Energiezähler** (HomeMatic: Name der Systemvariable [Typ: Zahl] für die Leistung, darf **nicht** identisch wie der **Sonoff Gerätename** sein)
      - _wird keine Übertragung von einer der beiden oder beider Variablen an die CCU gewünscht: Feld(er) leer lassen_
    - zusätzliche Option bei "**Sonoff Switch**":
      - **LED deaktiviert** deaktiviert die grüne LED im Normalbetrieb (keine Anzeige, wenn das Relais eingeschaltet ist)
    - **Touch als Sender** = das Relais schaltet nicht bei Berührung! Es wird lediglich der Touch-Impuls an die CCU als langer/kurzen Tastendruck gesendet
  - **IP der CCU2** (HomeMatic) oder des **MiniServers** (Loxone)
  - **Schaltzustand bei Boot**
    - **Aus**: nach Stromzufuhr bleibt das Relais aus
    - **letzter Zustand**: nach Stromzufuhr wird der letzte Schaltzustand wiederhergstellt
    - **Ein**: nach Stromzufuhr wird das Relais immer eingeschaltet
  - **Sonoff Gerätename** (Name des CUxD-Schalter-*Kanals* in HomeMatic) 
  - **Backend** eingesetztes Smarthome-System
  - **Loxone:**
    - **UDP-Port**

![SonoffConfig1](https://github.com/jp112sdl/SonoffHMLOX/blob/master/Images/Sonoff-ConfigMode1.png)