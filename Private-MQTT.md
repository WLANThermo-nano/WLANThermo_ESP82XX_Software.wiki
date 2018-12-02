Die MQTT-Schnittstelle des WLANThermo Nano bietet dir die Möglichkeit dein Nano in dein Smart Home System einzubinden. Benötigt wird dafür ein MQTT Server, der die Daten vom Nano abruft. In den gängigen Smart Home Softwarelösungen sind sog. MQTT-Adapter verfügbar, über die sich die Serverfunktion abbilden lässt. Siehe hierzu die Beschreibungen zu deinem Smart Home System. 

Für die Verbindung zum MQTT-Server werden dessen IP-Adresse im Netzwerk, der Port und die Anmeldedaten benötigt. Diese trägst du im Nano-Webinterface ein. QoS steht für "Quality of Service Level" und gibt die Art der Datensendung ein. Die jeweilige Einstellung hängt davon ab, wie der Server konfiguriert ist.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Web%20GUI/Private%20MQTT.png" alt="Private MQTT" width="700">
<br><br/>

Sobald die Schnittstelle aktiviert wurde und die Verbindung zum MQTT-Server aufgebaut werden konnte, sendet dein NANO die aktuellen Temperaturdaten im JSON-Format. Informationen zum Aufbau der JSON-API findest du hier im Wiki im Bereich API. Zur weiteren Verarbeitung der Daten müssen die Informationen aus dem JSON-Format transformiert werden. Über die API ist neben dem Auslesen von Daten zudem auch ein Setzen von Einstellungen möglich.