**Voraussetzungen:** 
  - installiertes CUxD-Addon auf der CCU
  - ein CUxD Gerät, das wie folgt erstellt wird:
    - Typ = (28) System
    - Funktion = Exec
    - Control = Taster
    - Name = SonoffSender    
  - es wird anschließend in der WebUI ein Gerät namens "SonoffSender" mit 16 Kanälen erzeugt.<br> 
Einen **Kanal** benenennt man nun um, wie hier z.B. in "**Sonoff1:1**". 

**Hinweis:**
Die Bezeichnung der Kanäle setzt sich immer aus dem im Sonoff eingegebenen **Gerätenamen** und **:1** zusammen!
 
![cuxddev](https://github.com/jp112sdl/SonoffHMLOX/blob/master/Images/CCU_CUxD_sonoffsender_anlegen.png)    
  
![cuxddevname](https://github.com/jp112sdl/SonoffHMLOX/blob/master/Images/CCU_Geraetebenennung_Sender.png)  

Das Relais lässt sich getrennt davon trotzdem noch via [HTTP](Direkte_HTTP_Steuerung) oder [UDP](UDP_Steuerung) steuern!