**Voraussetzungen:** 
  - installiertes CUxD-Addon auf der CCU
  - ein weiteres CUxD Gerät, das wie folgt erstellt wird:
    - Typ = (28) System
    - Funktion = Exec
    - Control = Schalter
    - Name = Sonoff    
  - es wird anschließend in der WebUI ein Gerät namens "Sonoff" mit 16 Kanälen erzeugt. 
Den ersten Kanal benenennt man um, wie hier z.B. in "Sonoff1". 
 
![cuxddev](https://github.com/jp112sdl/SonoffHMLOX/blob/master/Images/CCU_CUxD_sonoff_anlegen.png)    
  
![cuxddevname](https://github.com/jp112sdl/SonoffHMLOX/blob/master/Images/CCU_Geraetebenennung.png)  

**Einrichtung der Steuerung**

  Wechseln zu "Einstellungen" -> "Geräte" und in die Einstellung des Geräts/1.Kanals "Sonoff1" gehen.

  Unter "SWITCH|CMD_SHORT" wird der Ausschaltbefehl eingetragen:
  
  `/usr/local/addons/cuxd/curl -s http://{ip-des-sonoff}/0`

  In "SWITCH|CMD_LONG" wird der Einschaltbefehl eingetragen:
  
  `/usr/local/addons/cuxd/curl -s http://{ip-des-sonoff}/1`
  

 
  Abschließend mit OK speichern und jetzt kann das Sonoff Gerät über die Homematic Oberfläche geschaltet werden.
  
  
  
# Timer-Funktion
Der Aufruf der Einschalt-URL kann um den Parameter `?t=xxx` ergänzt werden.

xxx ist dabei die Anzahl an Sekunden, die der Sonoff eingeschaltet bleiben soll.

Beispiel für einen 2-Minuten-Timer:
`http://{ip-des-sonoff}/1?t=120`

Der Timer wird deaktiviert
  - wenn ein Ausschaltbefehl (`http://{ip-des-sonoff}/0`) gesendet wird
  - wenn ein Einschaltbefehl ohne Timer-Angabe (`http://{ip-des-sonoff}/1`) gesendet wird (Dauer-Ein)