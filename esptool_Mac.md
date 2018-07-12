### Installation der Firmware mittels esptool am Mac

<br><br/>
**Punkt 1: Überprüfen, dass Python installiert ist**

Ein Terminal öffnen und durch folgenden Befehl prüfen, ob Python installiert ist:

_python_

Nach der Eingabe des Befehls sollte eine Angabe zur Version erscheinen. Falls Python nicht vorhanden ist, die letzte Version von [Python 2.7](https://www.python.org/downloads/) installieren.

<br><br/>
**Punkt 2: esptool installieren**

Einen Ordner „Nano“ im Ordner „Downloads“ erstellen und in den Ordner "Nano" wechseln:

_cd ~/Downloads/Nano_

Das Tool „esptool“ von [GitHub](https://github.com/espressif/esptool) laden:

_git clone https://github.com/espressif/esptool.git_

Im Terminal in den Ordner \esptool wechseln:

_cd esptool_

und das Tool über das Terminal installieren:

_sudo python setup.py install_

<br><br/>
**Punkt 3: Firmware mittels esptool installieren**

Die beiden Firmware-Dateien fürs Nano von [GitHub](https://github.com/WLANThermo-nano/WLANThermo_nano_Software/releases) laden und im Ordner "esptool" speichern. Es werden die Dateien **nano_vx.x.x.bin** und **spiffs_vx.x.x.bin** vom letzten Release benötigt.

Nano per USB-Kabel mit dem Mac verbinden und COM-Port des USB-Anschlusses auslesen:

_ls /dev/tty.*_

**Hinweis:** Voraussetzung dafür ist, dass der USB-Treiber schon installiert wurde ([Schritt 1](https://github.com/WLANThermo-nano/WLANThermo_nano_Software/wiki/USB-Treiber)) und der FTDI bereits geflashed wurden ([Schritt 2](https://github.com/WLANThermo-nano/WLANThermo_nano_Software/wiki/FT_Prog)). Zudem sollte vor dem ersten Flashen des ESP der [AT-Test](https://github.com/WLANThermo-nano/WLANThermo_nano_Software/wiki/AT-Test) in einem Seriellen Monitor überprüft werden, um sicherzustellen, dass eine Verbindung zum ESP besteht.

Wenn alles bereit ist, kann die Firmware mit folgendem Terminal-Befehl installiert werden:

_sudo python esptool.py --baud 115200 --port /dev/tty.usbserial-XXX write_flash -fm dout 0x00000 nano_vx.x.x.bin 0xCB000 spiffs_vx.x.x.bin_

Bitte entsprechend den COM-Port anpassen und die Bezeichnung der aktuellen Dateien. Der Befehl kann dann z.B. so aussehen:

_sudo python esptool.py --baud 115200 --port /dev/tty.usbserial-DN2J34B0 write_flash -fm dout 0x00000 nano_v0.9.10.bin 0xCB000 spiffs_v0.9.10.bin_

Nach dem Aufruf der Funktion sollte im Terminal ein Upload der Firmware mit Fortschrittsanzeige zu erkennen sein.

<br><br/>
**Punkt 4: Nano starten**

Das wars mit der Installation. Die Nano-Platine vom USB-Port abziehen und neustarten. Durch Verbindung der Nano-Platine mit einem Seriellen Monitor (Baudrate: 115200) kann der Debug-Log beim Betrieb beobachtet werden und falls notwenidig zur Fehlersuche genutzt werden, falls sich einzelne Funktionen auf der Platine nicht aktivieren lassen.

Hierfür kann auch der Terminal genutzt werden. Dazu folgenden Befehl nutzen:

_screen /dev/tty.xxxx 115200_

Bitte entsprechend den COM-Port anpassen, wie bereits unter Punkt 3.

Die weitere Einstellung des WLANThermo Nano erfolgt dann simultan zu bereits fertig installierten Systemen. Siehe hierfür auch die [Quickstart-Anleitung](https://github.com/WLANThermo-nano/WLANThermo_nano_Software/wiki/QuickStart).




