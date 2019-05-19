Deine Nano verfügt über eine eigene Schnittstelle zur Sendung einer Alarm-Benachrichtigung auf dein mobiles Endgerät bei einem Kanalalarm entweder über den Messanger [Telegram](https://telegram.org/) (kostenlos) oder den Notification-Dienst [pushover](https://pushover.net/) (kostenpflichtig).

Erfordert die Aktivierung der Push-Benachrichtigung in den [Kanal-Einstellungen](https://github.com/WLANThermo-nano/WLANThermo_nano_Software/wiki/Kanal-Einstellungen), Internetzugriff (Verbindung zum WLANThermo-Server) sowie einen Account beim jeweiligen externen Benachrichtigungs-Dienst. Die Kommunktiation zum Push-Dienst (verschlüsselte Verbindung) wird über den WLANThermo-Server umgesetzt, da das Nano die API des Push-Dienstes selbst nicht direkt ansprechen kann.

Folgende Daten werden vom Dienst benötigt:

**Telegram**: Token, Chat ID<br>
**Pushover**: API Token/Key, User Key

Informationen zur Einrichtung eines Telegram-Bots und dem Auslesen des Token sowie der ChatID z.B. unter: [Link](https://www.tutonaut.de/anleitung-einfuehrung-in-telegram-bots-nachrichten-und-dateien-aus-dem-terminal-senden/).<br>
Informationen zur Einrichtung eines pushover-Accounts unter [pushover](https://pushover.net/support).

Nach dem Eintragen der Dienst-Daten kannst du dir zum Testen der Daten eine Testnachricht schicken lassen. Hierfür einfach den Button "Testnachricht senden" nutzen. Danach bitte nicht vergessen die Einstellungen zu speichern.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Web%20GUI/Notification-Einstellungen.png" alt="Push Notification" width="700">
<br><br/>

Beispielhafte Account-Daten:

**Telegram**

Token (45 Zeichen): 280220123:AAHdw_5QeO1lfIhXU8ja_IlpSSg2gYTJXXX<br>
ChatID (9 Zeichen): 256288665

**Pushover**

API Token (30 Zeichen): am7hrgkizhxbz89411y17kzo5w59jj   
User Key (30 Zeichen):  uxg4kym3shnhwjnz3ft5min2cwwest

**Hinweis**: In der aktuellen Softwareversion v0.9.9 wird pro Temperaturüberschreitung nur einmal eine Benachrichtigung über den externen Dienst versendet. Seit dem PreRelease v1.0.1 kann eine Sendewiederholung (bis zu 10x) angeben werden. 


