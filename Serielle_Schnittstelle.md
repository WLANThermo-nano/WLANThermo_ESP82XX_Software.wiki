Um eine serielle Verbindung zur Nano-Platine kann entweder der in der Arduino IDE verbaute Serielle Monitor oder z.B. das externe Programm PUTTY genutzt werden. Für die Verbindung muss in beiden Fällen eine Baudrate von 115200 gewählt werden.

Wenn noch nicht geschehen, wird bei der ersten Verbindung vermutlich der Treiber des auf der Nano verbauten USB-Devices benötigt. Infos dazu findest du [hier](https://github.com/WLANThermo-nano/WLANThermo_nano_Software/wiki/USB-Treiber).

Das Programm PUTTY kann hier runtergeladen werden: [Putty](http://www.putty.org/)

Folgende Einstellungen sind in Putty vorzunehmen.

Bereich Session:
* Conection type: Serial auswählen
* Serial line: COM6 – hier wird die COM Schnittstelle die im Gerätemanager ausgelesen wurde eingetragen
* Speed: 115200

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Anleitung/Putty_1x.jpg" alt="PuttySession" width="500">
<br><br/>

Bereich Terminal:
* Local echo: Force on
* Local line editing: Force on

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Anleitung/Putty_3x.jpg" alt="PuttyTerminal" width="500">
<br><br/>

Werden diese Optionen im Bereich Terminal angewählt, kann man Befehle im Terminalfenster eingeben und der Enter-Taste zur Nano-Platine senden. Welche Befehle zur Verfügung stehen, kann in der Datei c_com.h im Projektordner eingesehen werden.

Mit dem Button „Open“ kann man jetzt die Verbindung mit der Nano-Platine aufbaut werden. Es öffnet sich automatisch ein Terminalfenster. Wenn die serielle Verbindung steht, kann man diese testen indem man den Befehl _help_ übermittelt. Wenn die Nano-Platine antworte ist die Verbindung erfolgreich aufgebaut.