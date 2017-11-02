# Einrichtung von Befehlen

## Loxone -> Sonoff: Virtueller Ausgang

- **Virtueller Ausgang** 
  - Adresse = ``http://<IP des Sonoff Gerätes im Netzwerk>``
  (bspw. ``http://192.168.1.123``)
  - **Virtueller Ausgang Befehl**
    - Befehl bei EIN: ``/1``
    - HTTP Methode bei EIN: ``GET``
    - Befehl bei AUS: ``/0``
    - HTTP Methode bei AUS: ``GET``
    - Als Digitalausgang verwenden: ``☑``

## Sonoff -> Loxone: Virtueller UDP Eingang

- **Virtueller UDP Eingang**
  - UDP Empfangsport: ``<wie im Sonoff definiert>``
  (bspw. ``7000``)
  - **Virtueller UDP Eingang Befehl**
    - Bezeichnung ``<Sonoff Schaltername>_ein``
    - Befehlserkennung: ``<Sonoff Schaltername>=1``
    - Als Digitaleingang verwenden: ``☑``
  - **Virtueller UDP Eingang Befehl**
    - Bezeichnung ``<Sonoff Schaltername>_aus``
    - Befehlserkennung: ``<Sonoff Schaltername>=0``
    - Als Digitaleingang verwenden: ``☑``

## Beispielimplementation mit einem 2 Tasten "Schalter" für ein Bad Radio
![Loxone Config](https://github.com/jp112sdl/SonoffHMLOX/blob/develop/Images/Loxone_Config_Plan.png?raw=true)

