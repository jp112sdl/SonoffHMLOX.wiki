**Der Sonoff kann gesteuert werden, in dem nachfolgend aufgeführte URLs bspw. via curl oder im Browser aufgerufen werden:**

| Befehl | Aufruf<br>`http://<ip>/...` |
|----------|:-------------:|
ausschalten | `0` oder `off`
ausschalten und Senden des<br>Schaltvorgangs an die Zentrale | `0?ts=1` oder `off?ts=1`
einschalten | `1` oder `on`
einschalten und Senden des<br>Schaltvorgangs an die Zentrale | `1?ts=1` oder `off?ts=1`
einschalten<br>(mit Timer) | `1?t=xx`<br>`xx` = Einschaltdauer in Sekunden
umschalten | `2` oder `toggle`
Status abfragen | `getState`
Gerät neustarten | `reboot`
Gerät neustarten<br>und in den Konfigurationsmodus versetzen | `bootConfigMode`
Leistungswerte anzeigen<br>_nur Sonoff POW_ | `getPower`



Der Timer kann auch nachträglich gesetzt werden, wenn das Gerät bereits eingeschaltet ist.

Ein Timer-Wert von `0` deaktiviert den Timer und schaltet das Gerät dauerhaft ein.

**Beispiele:**

Einschalten = `http://<ip>/1`

Einschalten und Senden des Schaltzustands an die Zentrale = `http://<ip>/1?ts=1`

Einschalten für 1 Minute = `http://<ip>/1?t=60`



