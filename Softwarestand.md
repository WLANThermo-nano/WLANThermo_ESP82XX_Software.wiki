Je nach installiertem Softwarestand gibt es unterschiedliche Möglichkeiten die installierte Version herauszufinden. Im folgenden werden zwei Möglichkeiten aufgeführt, die an den derzeit aktuellen Versionen funktionieren sollten.

<br></br>
**Möglichkeit 1: Software-Version am OLED auslesen**

Hierfür musst du am OLED von der Temperaturdarstellung ins Hauptmenü wechseln (langer Tastendruck rechts). Danach im Hauptmenü zum Eintrag "System" wechseln (2x kurzer Tastendruck rechts) und bestätigen (langer Tastendruck rechts). Dann bis zum Eintrag "Firmware" vorrücken (mehrfach kurzer Tastendruck rechts), dort steht dann die installierte Version. Am Ende wieder ins Temperaturmenü wechseln (2x langer Tastendruck links). Weitere Informationen zur Bedienung am OLED findest du [hier](https://github.com/WLANThermo-nano/WLANThermo_nano_Software/wiki/OLED).

<br></br>
**Möglichkeit 2: Software-Version aus der http-Schnittstelle auslesen**

Hierfür muss du mit einem wlanfähigen Endgerät auf das Webinterface deines Nano zugreifen können. Dann erweiterst du die Adresse in der Adresszeile deines Browser zu "IPdeinesNano/settings" und rufst die Seite im Browser auf. Es öffnet sich eine Textausgabe mit unterschiedlichen Informationen. Such den Eintrag "version", dahinter steht die aktuell installierte Version, z.B. "v0.8.0". Weitere Informationen zur http-Schnittstelle findest du [hier](https://github.com/WLANThermo-nano/WLANThermo_nano_Software/wiki/HTTP).

<br></br>
Zurück zu [Online-Update](https://github.com/WLANThermo-nano/WLANThermo_nano_Software/wiki/Update).