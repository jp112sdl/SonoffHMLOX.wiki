**Voraussetzungen:** 
  - installiertes CUxD-Addon auf der CCU
  - ein weiteres CUxD Gerät, das wie folgt erstellt wird:
    - Typ = (28) System
    - Funktion = Exec
    - Control = Schalter
    - Name = Sonoff    
 
 
![cuxddev](https://github.com/jp112sdl/SonoffHMLOX/blob/master/Images/CCU_CUxD_sonoff_anlegen.png)   
<br>
Es wurde anschließend in der WebUI ein Gerät namens "Sonoff" mit 16 Kanälen erzeugt.  
Mit einem einzelnen CUxD **Gerät** mit 16 **Kanälen** sind somit 16 verschiedene Sonoffs steuerbar.<br>
<br>WebUI: Einstellungen->Geräte:<br>  
![cuxddevname](https://github.com/jp112sdl/SonoffHMLOX/blob/master/Images/CCU_Geraetebenennung.png)  
<br>
Nun benennt man einen der Kanäle, wie hier z.B. in **Sonoff1**.<br> 
**Achtung:**<br>Der Name des CUxD **Gerätes** darf nicht den selben Namen haben, wie einer der CUxD **Kanäle** und somit auch nicht wie der Gerätename des Sonoff!<br>
**Achtung:**<br>Der Name des jeweiligen verwendeten **CUxD Kanals** muss mit dem **Sonoff Gerätenamen** in der [Konfiguration](https://github.com/jp112sdl/SonoffHMLOX/wiki/Sonoff_Konfiguration) übereinstimmen!



**Einrichtung der Steuerung**

  Wechseln zu "Einstellungen" -> "Geräte" und in die Einstellung des Geräts/1.Kanals "Sonoff1" gehen.

  Unter "SWITCH|CMD_SHORT" wird der Ausschaltbefehl eingetragen:
  
  `/usr/local/addons/cuxd/curl -s http://1.2.3.4/0`

  In "SWITCH|CMD_LONG" wird der Einschaltbefehl eingetragen:
  
  `/usr/local/addons/cuxd/curl -s http://1.2.3.4/1`
  

  **1.2.3.4 ist durch die IP-Adresse des Sonoff zu ersetzen!**<br><br>
  Abschließend mit OK speichern und jetzt kann das Sonoff Gerät über die Homematic Oberfläche geschaltet werden.
  
  
  
# Timer-Funktion
Der Aufruf der Einschalt-URL kann um den Parameter `?t=xxx` ergänzt werden.

xxx ist dabei die Anzahl an Sekunden, die der Sonoff eingeschaltet bleiben soll.

Beispiel für einen 2-Minuten-Timer:
`http://1.2.3.4/1?t=120`

Der Timer wird deaktiviert
  - wenn ein Ausschaltbefehl (`http://1.2.3.4/0`) gesendet wird
  - wenn ein Einschaltbefehl ohne Timer-Angabe (`http://1.2.3.4/1`) gesendet wird (Dauer-Ein)

# Zusätzlicher Taster oder Schalter an GPIO Pin 14
Auf der Platine des Sonoff Switch befindet sich ein digitaler Eingang.<br>
An ihn lässt sich ein externer (Wand-)Taster/Schalter (GPIO14 / GND) anschließen.<br>
![gpio14](https://github.com/jp112sdl/SonoffHMLOX/blob/master/Images/GPIO14_1.jpg)  
<br>
In der Konfiguration kann man nun auswählen, wie man den GPIO14 nutzen möchte.<br>
`GPIO 14 Mode`
 - `Taster`: Ein Tastendruck toggelt (wechselt) zwischen Ein und Aus
 - `Schalter (absolut)`: Die Schalterposition bspw. "unten" ist immer aus und "oben" ist immer an.<br>**Achtung: Wird über einen externen Befehl ein Schaltvorgang ausgelöst, so ist an der Schalterposition nicht mehr eindeutig erkennbar, ob der Sonoff ein- oder ausgeschaltet ist!**
  - `Schalter (toggle)`: Ein Wechsel der Schalterposition führt einen Wechsel des Schaltzustands des Sonoff durch.
<br>

`GPIO14 nur Sender`<br>
Ist der `GPIO 14 Mode`: `Taster` gewählt, kann der GPIO 14 Eingang als CUxD-Taster verwendet werden - ohne einen Schaltvorgang auszulösen.<br>Es entsteht dadurch ein separater Sender-Kanal.<br>
Um diese Funktion zu nutzen, ist ein CUxD Taster einzurichten, dessen Bezeichnung so lautet, wie der Sonoff Gerätename mit dem Zusatz `:1`<br>
Beispiel:<br>
Sonoff Gerätename = SonoffWohnzimmer<br>
so lautet der Name des CUxD Tasters SonoffWohnzimmer:1<br>
siehe auch Anleitung [Sonoff Touch als Sender](https://github.com/jp112sdl/SonoffHMLOX/wiki/HomematicTouchAsSender)