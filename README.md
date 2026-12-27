# Turm-Schlacht im Wald

Ein Handyspiel: 10 gegen 10 mit Schaumstoff-Pfeilen. Wer alle Gegner abschießt, erobert den Turm.

- **Allein:** Leicht, Mittel oder Schwer drücken.
- **Zusammen:** Einer drückt „Zusammen spielen“ und „Neues Spiel“ und bekommt einen Code. Die anderen tippen den Code ein oder öffnen den geschickten Link.

Das Spiel braucht keine Installation und kein Konto. Es besteht nur aus den Dateien in diesem Ordner.

Zum Zusammenspielen verbinden sich die Handys direkt miteinander (WebRTC). Den Kontakt stellt der kostenlose PeerJS-Dienst her. Mitspieler können dabei technisch die IP-Adressen der anderen sehen. Klappt das nicht, zum Beispiel mit mobilen Daten, laufen die Spieldaten (Tiernamen, Farben, Positionen) über einen öffentlichen MQTT-Vermittler (HiveMQ oder EMQX). Diese Daten sind nicht geheim. Das Handy, das das Spiel eröffnet hat, muss offen bleiben.

Enthalten: [PeerJS](https://peerjs.com) (MIT), [Eclipse Paho](https://github.com/eclipse-paho/paho.mqtt.javascript) (EPL/EDL) und die Schrift Lilita One (SIL OFL).
