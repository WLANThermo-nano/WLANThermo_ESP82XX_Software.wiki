<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Anleitung/Schema.png" alt="Schema" width="800">
<br><br/>

**Micro-USB-Buchse und Lade-LED**

Die Energieversorgung erfolgt über die Micro-USB-Buchse. Beim Anschluss einer USB-Spannungsquelle (USB-Netzteil, Powerbank oder USB-Host) übernimmt diese die Energieversorgung des WLANThermo. Der intern verbaute Akku wird geladen, bis er komplett aufgeladen ist. Während des Ladeprozesses leuchtet die rote LED neben der USB-Buchse. Der Ladestrom unterscheidet sich anhängig von der angeschlossenen USB-Quelle. Bei Anschluss eines USB-Netzteils oder einer Powerbank beträgt der Ladestrom maximal 500 mA. Als Netzteil sollte mindestens eine 1A Version zum Einsatz kommen. Bei der Energieversorgung über einen USB-Host wird der Ladestrom auf maximal 285 mA gedrosselt, um den Host nicht zu überlasten. 

Hinweis: Einige USB-Netzteile (z.B. von Raspberry oder Apple) entsprechen nicht dem gängigen USB-Standard. Bei Verwendung eines solchen Netzteils an einem WLANThermo Nano wird dieses vom WLANThermo als nicht vertrauenswürde Quelle eingestuft und ein Betrieb ist nicht möglich. In diesem Fall bitte ein anderes Netzteil verwenden. 

<br></br>
**Batteriebetrieb**

Ohne angeschlossene USB-Quelle kann das WLANThermo Nano im Batteriebetrieb mittels des ON/OFF-Schalters ein bzw. ausgeschaltet werden. Es erfolgt eine komplette Trennung der Spannungsversorgung, sodass die Batterie im OFF-Zustand nicht weiter entladen wird. Beim Einschalten führt das WLANThermo einen Neustart durch. Der Startvorgang dauert etwa 3 - 4 Sekunden. In dieser Zeit wird versucht eine WLAN-Verbindung aufzubauen. Wird kein bekanntes Netz gefunden, wird ein AP aufgebaut. Der Startvorgang ist beendet, sobald die Temperaturdaten für Kanal 1 angezeigt werden. Ist die interne Batterie entladen sollte das WLANThermo abgeschaltet und neu aufgeladen werden. Erfolgt keine Abschaltung des Systems trotz entladener Batterie wird ein Warnhinweis auf dem OLED angezeigt. Erfolgt dennoch keine Abschaltung läuft das System so lange weiter, bis der Entladeschutz der Batterie zum Einsatz kommt und das System abschaltet. Diese Funktion sollte als Sicherheitsfunktion angesehen werden und ist nicht als Standardvorgehen gedacht.

<br></br>
**Netzbetrieb**

Im USB-Netzbetrieb, wenn das WLANThermo Nano mit einer externen Energiequelle verbunden ist, läuft das WLANThermo immer, egal in welcher Stellung der Schalter steht. Eine Bedienung des WLANThermo ist allerdings nur im Zustand ON möglich. Im OFF-Zustand wird hingegen ein Ladehinweis im OLED angezeigt. Bei einem Switch von OFF nach ON wird wie im Batteriebetrieb ein Neustart des Systems ausgeführt.
