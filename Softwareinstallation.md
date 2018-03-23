Im Folgenden werden die Schritte zur Installation der Software auf eine neue gelötete Nano-Platine aufgeführt.

**Hinweis**: Bei fertigen Platinen / kompletten WLANThermo Nano, die aus dem Entwicklerkreis kommen, ist die Vorbereitung schon erfolgt und muss nicht mehr durchgeführt werden. Ein Update der Software kann bequem über die Online-Updatefunktion erfolgen.

<br><br/>
### Schritt 1: Installation des USB Treibers

Beim Verbinden der Nano-Platine mit einem PC wird das Gerät erkannt und es muss der USB Treiber installiert werden. Die Erkennung des Device und die automatische Installation kann etwas dauern, also bitte etwas warten bis alles abgeschlossen ist. Sollte das System den Treiber nicht automatisch finden bzw. installieren, muss die Treiberinstallation manuell erfolgen. In diesem Fall erscheint im Gerätemanager folgende Darstellung.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Anleitung/FT23x%20USB_1x.jpg" alt="Gerätemanager" width="300">
<br><br/>

Manuelle Installation des benötigten USB Treibers:
* Die Treiber für das entsprechende Betriebssystem können hier runtergeladen werden: [FTDICHIP]( http://www.ftdichip.com/Drivers/VCP.htm)
 (empfohlen wird die „setup executable“ Version zu nutzen).
* Nachdem die Datei heruntergeladen und entpackt wurde, kann durch einen Doppelklick auf die .exe-Datei die Installation gestartet werden. Danach bitte den Anweisungen am Bildschirm folgen. Der Vorgang kann einige Zeit dauern.

Wenn die Installation abgeschlossen ist, sollte der Gerätemanager so aussehen:

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Anleitung/FT23x%20USB_2ax.JPG" alt="Gerätemanager" width="300">

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Anleitung/FT23x%20USB_2bx.jpg" alt="Gerätemanager" width="321">
<br><br/>

Vorausgesetzt die Nano-Platine ist mit dem PC über ein entsprechendes USB Kabel verbunden und die Treiber sind installiert, findet man im Gerätemanager unter dem Punkt _Anschlüsse (COM & LPT)_ den Virtuellen Seriellen Port der für die weiteren Schritte benötigt wird.

Im Beispiel ist das COM6, was sich aber je nach System unterscheidet.

<br><br/>
### Schritt 2: Vorbereitung zum Flashen des FTDI Device mittels FT PROG

Das Programm **FT Prog** kann hier runtergeladen werden: [FT_PROG](http://www.ftdichip.com/Support/Utilities.htm#FT_PROG)

Empfohlene Vorgehensweise:
1. Das Programm FT Prog öffnen.
1. Das USB Device anschließen und danach suchen (Lupensymbol drücken).
1. Wenn das Device gefunden wurde sollte es so aussehen:

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20FTProg/Bild%20nach%20suchen.JPG" alt="FT_PROG" width="500">
<br><br/>

4. Im Bereich _Chip Details_ sollte „ FT X Series“ stehen:

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20FTProg/chip%20details.JPG" alt="ChipDetails" width="500">
<br><br/>

5. Der Bereich _USB Device Descriptor_ bleibt unverändert:

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20FTProg/descriptor.JPG" alt="DeviceDescriptor" width="500">
<br><br/>

6. Im Bereich _USB Config Descriptor_ muss folgendes eingestellt werden:

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20FTProg/config%20descriptor.JPG" alt="ConfigDescriptor" width="500">
<br><br/>

7. Der Bereich _USB String Descriptors_ bleibt unverändert:

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20FTProg/string%20descriptor.JPG" alt="StringDescriptor" width="500">
<br><br/>

8. Im Bereich _Hardware Specific_:
* Unter _Port A_ als Driver „Virtual COM Port“ einstellen:

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20FTProg/porta%20virtual%20driver.JPG" alt="VirtualComPort" width="500">
<br><br/>

* Im Bereich _Battery Charge Detect_ folgendes einstellen:

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20FTProg/Battery%20charge%20%20detect.JPG" alt="ChargeDetect" width="500">
<br><br/>

* Im Bereich _Invert RS232 Signals_ darf kein Haken gesetzt sein:

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20FTProg/invert%20rs232.JPG" alt="InvertRS232Signals" width="500">
<br><br/>

* Im Bereich _CBUS Signals_ muss folgendes eingestellt werden:

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20FTProg/cbus.JPG" alt="CBUS" width="500">
<br><br/>


Nachdem alle Einstellungen vorgenommen wurden, kann das Device mit einem Klick auf das _Blitz-Icon_ programmiert werden. Es öffnet sich ein Fenster. Dort auf den Button „Program“ drücken:

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20FTProg/programieren%20fenster.JPG" alt="Program" width="500">
<br><br/>

Wenn der Vorgang abgeschlossen ist, sollte das Programm **FT Prog** beendet und das Device vom USB Port getrennt werden.

**Achtung**
Erst nachdem das Device wieder an den USB Port angeschlossen und neu gestartet wurde, sind die Änderungen wirksam.
Da das Device neu konfiguriert wurde kann es sein, dass auch ein neuer USB Treiber installiert werden muss. Dieses kann im Gerätemanager überprüft werden (siehe Schritt 1). Des Weiteren kann dem Device nach der neuen Treiber Installation auch ein anderer COM Port zugewiesen worden sein.

<br><br/>
### Schritt 3: Installation der Software mittels Arduino IDE






