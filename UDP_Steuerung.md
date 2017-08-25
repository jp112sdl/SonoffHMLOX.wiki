### UDP-Port: 6676
**Der Sonoff kann gesteuert werden, in dem nachfolgend aufgeführte Zeichenfolgen bspw. via socat an ihn gesendet werden:**

| Befehl | Zeichenfolge |
|----------|:-------------:|
ausschalten | `0` oder `off`
einschalten | `1` oder `on`
einschalten<br>(mit Timer) | `1?t=xx`<br>`xx` = Einschaltdauer in Sekunden
umschalten | `2` oder `toggle`
Gerät neustarten | `reboot`
Gerät neustarten<br>und in den Konfigurationsmodus versetzen | `bootConfigMode`

Der Timer kann auch nachträglich gesetzt werden, wenn das Gerät bereits eingeschaltet ist.

Ein Timer-Wert von `0` deaktiviert den Timer und schaltet das Gerät dauerhaft ein.

Beispielaufrufe in der Linux-Shell mit socat:

Gerät einschalten:
`echo "1" | socat - udp-sendto:<ip>:6676`

Gerät 10 Sekunden einschalten:
`echo "1?t=10" | socat - udp-sendto:<ip>:6676`

Gerät ausschalten:
`echo "0" | socat - udp-sendto:<ip>:6676`
<br><br><br>
**Es ist auch möglich, ALLE Sonoff zu schalten:**

`echo "0" | socat - UDP4-DATAGRAM:192.168.178.255:6676,broadcast,range=192.168.178.0/24`

=> schaltet alle Sonoff im Subnetz 192.168.178.0/24 aus