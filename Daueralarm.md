Hier findest du eine Antwort auf die Frage: Wie kann ich bei einer Temperaturüberschreitung einen dauerhaften Alarm über den Telegram Bot erzeugen, sodass ich sicher aus dem Schlaf geweckt werde?

**Hinweis:** Diese Methode erstellt einen wirklich dauerhaften Alarm. Die einzige Möglichkeit ihn abzuschalten besteht darin, das Senden von Daten an Thingspeak über das Webinterface zu unterbrechen.

<br></br>
Folgende Schritte sind zum Einrichten des dauerhaften Alarms notwendig:

<br></br>
**Punkt 1: Thingspeak-Account einrichten**

Als erstes wird ein Thingspeak-Account benötigt. Hierfür legst du unter www.thingspeak.com einen kostenlosen Account an.

<br></br>
**Punkt 2: In Thingspeak einen Channel erstellen**

Nun erstellst du auf der Thingspeak-Homepage unter Channels/MyChannels über den Button "New Channel" einen neuen Channel. Gib dem Channel einen Namen. Je nach dem welche der 8 Messkanäle einen dauerhaften Alarm erzeugen sollen, wählst du unter Field 1 bis Field 8 die entsprechenden Felder passend zur Kanalnummer aus. Mehr musst du im Formular nicht eintragen. Ganz unten den Channel speichern in dem du auf das Feld "Save Channel" drückst.

<br></br>
**Punkt 3: Write API Key und Channel ID auslesen und im Webinterface eintragen**

Nach dem Speichern des Channels öffnet sich dieser und du siehst direkt die zum Channel gehörende Channel ID. Diese trägst du direkt im Webinterface deines Nanos im Bereich IoT ins Feld "Channel ID" ein und speicherst. Als nächstes gehst du wieder zum Channel und öffnest den Menü-Punkt "API-Keys". Dort findest du an oberster Stelle den "Write API Key" des Channels. Diese trägst du ebenfalls im Webinterface im entsprechenden Feld ein. Speichern nicht vergessen.

<br></br>
**Punkt 4: Verbindung zu Thingspeak testen**

Als nächstest testest du, dass die Datenübermittlung zu Thingspeak funktioniert. Hierfür stetzt du im Webinterface den Haken bei "Thingspeak aktivieren" und speicherst. Außerdem schließt du an die im Channel ausgewählten Kanäle einen Messfühler an, sodass Temperaturdaten aufgezeichnet werden. Nach kurzer Zeit sollten die ersten Temperaturwerte im Thingspeak-Channel angezeigt werden.

<br></br>
**Punkt 5: Telegram-Bot erstellen und Token und Chat ID auslesen**

Folge zum Einrichten des Telegram-Bots und dem Auslesen des Token sowie der ChatID bitte den Anweisungen unter diesem [Link](https://www.tutonaut.de/anleitung-einfuehrung-in-telegram-bots-nachrichten-und-dateien-aus-dem-terminal-senden/). Speichere dir am Ende den Token und die ChatID in einem Textfile ab.

<br></br>
**Punkt 6: Alarmbenachrichtigung zu Telegram über ThingHTTP einrichten**

Wechsel nun in Thingspeak zu Apps/ThingHTTP und lege dort ein neues ThingHTTP über den Button "New ThingHTTP" an. Im Formular füllst du folgende Felder aus. 

_Name:_ Telegram Notification

_URL:_ https://api.telegram.org/bot2802201xx:AAHdw_5QeO1lfIhXU8ja_IlpSSg2gYTJXtU/sendMessage

(An dieser Stelle ersetzt du im hier angezeigten Link den Token nach "bot" durch deinen 45-stelligen Token.)

_Method:_ POST

_Content Type:_ application/x-www-form-urlencoded

_HTTPVersion:_ 1.1

_Body:_ chat_id=256298664&text=ALARM

(Auch an dieser Stelle bitte die angezeigte ChatID durch deine ChatID ersetzen.)

Mit "Save ThingHTTP" alles Speichern.

<br></br>
**Punkt 7: React in Thingspeak erstellen**

Als nächstes wechselst du in Thingspeak zu Apps/React und erstellst mit "New React" einen neuen Eintrag. Mit den Reacts erstellst du nun für jeden Kanal seperat einen dauerhaften Alarm über Telegram. Im sich öffnenden Formular füllst du nun folgende Felder aus:

_React Name:_ Alarm Kanal 1

_Condition Type:_ Numeric

_Test Frequency:_ On Data Insertion

_Condition:_ If Channel -> hier wählst du den unter Punkt 2 erstellten Channel aus

field -> hier wählst du den Messkanal für den Alarm aus

is greater than -> für eine obere Temperaturgrenze oder is less than -> für untere Temperaturgrenze

und darunter trägst du die Grenztemperatur ein

_Action:_ ThingHTTP und wähle den unter Punkt 6 erstellten ThingHTTP aus

_Options:_ Run action each time condition is met

Am Ende wieder speichern.

<br></br>
**Punkt 8: Alarm testen**

Zum Testen des dauerhaften Alarms erwärme nun einen der Messkanäle zu dem es einen React gibt über die im React eingestellte Temperatur. Nun sollte alle 30s ein Alarm über Telegram erscheinen, so lange wie der Kanal eine Übertemperatur hat. Den Sendeintervall kannst du im Bereich IoT im Webinterface auch noch auf 15sec herabsenken, um häufiger benachrichtigt zu werden.

<br></br>
**Hinweis:** Wie bereits erwähnt lässt sich dieser Alarm nur deaktivieren, indem man entweder den React in Thingspeak löscht, den Messfühler aus der Buchse entfernt oder die Datenübertagung zu Thingspeak abschaltet.



