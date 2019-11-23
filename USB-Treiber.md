### Schritt 1: Installation des USB Treibers

Beim Verbinden der Nano-Platine mit einem PC wird das Gerät erkannt und es muss der USB Treiber installiert werden. Die Erkennung des Device und die automatische Installation kann etwas dauern, also bitte etwas warten bis alles abgeschlossen ist. Sollte das System den Treiber nicht automatisch finden bzw. installieren, muss die Treiberinstallation manuell erfolgen. Je nach Modell wird entweder der Treiber für den FTDI FT232 oder den CH340C benötigt.

**FTDI FT232:**
In diesem Fall erscheint im Gerätemanager folgende Darstellung.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Anleitung/FT23x%20USB_1x.jpg" alt="Gerätemanager" width="300">
<br><br/>

Manuelle Installation des benötigten USB Treibers:
* Die Treiber für das entsprechende Betriebssystem können hier runtergeladen werden: [FTDICHIP]( http://www.ftdichip.com/Drivers/VCP.htm)
 (empfohlen wird die „setup executable“ Version zu nutzen).
* Nachdem die Datei heruntergeladen und entpackt wurde, kann durch einen Doppelklick auf die .exe-Datei die Installation gestartet werden. Danach bitte den Anweisungen am Bildschirm folgen. Der Vorgang kann einige Zeit dauern.

**CH340C:**
Ab Dezember 2019 kommt anstelle des FTDI USB-Interface ein CH340C zum Einsatz. Eine Anleitung zur Installation des Treibers ist hier zu finden: [Link](https://learn.sparkfun.com/tutorials/how-to-install-ch340-drivers/all#windows-710)


Wenn die Installation abgeschlossen ist, sollte der Gerätemanager so aussehen:

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Anleitung/FT23x%20USB_2ax.JPG" alt="Gerätemanager" width="300">

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Anleitung/FT23x%20USB_2bx.jpg" alt="Gerätemanager" width="321">
<br><br/>

Vorausgesetzt die Nano-Platine ist mit dem PC über ein entsprechendes USB Kabel verbunden und die Treiber sind installiert, findet man im Gerätemanager unter dem Punkt _Anschlüsse (COM & LPT)_ den Virtuellen Seriellen Port der für die weiteren Schritte benötigt wird.

Im Beispiel ist das COM6, was sich aber je nach System unterscheidet.
