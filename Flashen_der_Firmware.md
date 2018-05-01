### Flashen des Sonoff Devices

Zum Einspielen der Firmware auf das Sonoff-Gerät, ist ein FTDI-Adapter erforderlich.
Diesen gibt es bspw. bei [Amazon](https://www.amazon.de/FT232RL-FTDI-USB-auf-TTL-Serienadapter-Arduino/dp/B00HSXDGOE)

**Nochmals der Hinweis: Während der Arbeiten am geöffneten Gerät darf keine Netzspannung anliegen!**

Wer den Code nicht selbst kompilieren möchte/kann, hat die Möglichkeit, die neueste Binärdatei bei den 
  - [Releases](https://github.com/jp112sdl/SonoffHMLOX/releases) herunterzuladen und mit dem 
  - [ESP Loader](https://github.com/jp112sdl/SonoffHMLOX/raw/master/tools/ESPLoader.exe) direkt auf den Sonoff zu laden. 

**Vorbereitungen:**
  - FTDI-Adapter **[Der Jumper muss unbedingt auf 3.3V stecken!]** noch **nicht** mit dem PC verbinden
  - Sonoff mit dem FTDI-Adapter verbinden ([Switch](Switch_FTDI), [S20](S20_FTDI), [POW](POW_FTDI), [OBI WiFi Steckdose](Obi_FTDI))
  - Flash-Modus aktivieren:
    - Sonoff:
      - Taster gedrückt halten
      - FTDI-Adapter mit dem USB-Port des PC verbinden
      - Taster loslassen
    - OBI Steckdose:
      - GPIO0 mit GND verbinden
  - COM-Port des FTDI-Adapter im Windows-Gerätemanager notieren (oder merken :))

Nun den ESP Loader starten und den entsprechenden COM-Port sowie die Firmwaredatei auswählen.

![Flasher1](https://github.com/jp112sdl/SonoffHMLOX/blob/master/Images/ESP_Flasher1.png)

Mit einen Klick auf den Button "Flash" wird der Flash-Vorgang gestartet.

![Flasher2](https://github.com/jp112sdl/SonoffHMLOX/blob/master/Images/ESP_Flasher2.png)

Nach Beenden des Vorgangs, den Sonoff nicht sofort vom Adapter trennen!

Es erscheint im Log-Fenster die Debug-Ausgabe des Sonoff.

Der Flash-Vorgang war erfolgreich, wenn eine Ausgabe ähnlich wie auf dem Bild erscheint und die grüne LED anfängt, schnell zu blinken.

![Flasher3](https://github.com/jp112sdl/SonoffHMLOX/blob/master/Images/ESP_Flasher3.png)

Jetzt kann der Sonoff vom FTDI-Adapter getrennt werden, sofern man nicht sofort die [Erstkonfiguration](https://github.com/jp112sdl/SonoffHMLOX/wiki/Sonoff_Konfiguration) durchführen möchte.