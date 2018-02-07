Die Funktionsvielfalt des Pitmasters deiner Nano ist abhängig von der Hardwareversion und der Firmwareversion. Damit du mit deinem WLANThermo einen Lüfter ansteuern kannst, brauchst du zum einen die Hardware-Erweiterung Cuboid sowie eine Firmwareversion von mindestens v0.6.6. Die Ansteuerung eines Servos wiederum erfordert eine Firmwareversion von mindestens v1.0.0. Neuer ist natürlich besser, also falls ein Update angeboten wird (ein gelbes Ausrufezeichen rechts oben im Webinterface) dann erst mal dieses durchführen.

Informationen dazu wie du deinen Aktor (SSR, Lüfter oder Servo) an deine WLANThermo anschließen kannst, findest du in der [Hardwarebeschreibung](https://github.com/WLANThermo-nano/WLANThermo_nano_Software/wiki/Hardware).

Der Pitmaster der Nano kennt vier Betriebsmodi:

**off**: sollte klar sein. Der Pitmasterausgang wird auf GND gelegt, angeschlossene Aktoren werden abgeschaltet. Ein gestarteter Autotune wird abgebrochen.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Web%20GUI/Pitmaster-off.png" alt="Pitmaster:off" width="700">
<br><br/>

**manual**: entspricht einer klassischen Steuerung. Bei eingestelltem Profil kann der Pitmasterausgang direkt mit einem Steuersignal (Pitmaster-Wert) zwischen 0 - 100% angesprochen werden. Die Einstellung wird aktiv nachdem "Speichern" gedrückt wurde. Das Webinterface stellt standardmäßig 3 Profile zur Verfügung (auswählbar über das Dropdown-Menü), welche aber überschrieben und abgeändert werden können.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Web%20GUI/Pitmaster-Profil.png" alt="Pitmaster:Profil" width="300">
<br><br/>

Nach dem Start des Pitmasters, sollte auf dem OLED ein "M" erscheinen, was den Betrieb des Pitmasters im Modus "manual" anzeigt, zusätzlich wird der eingegebene Pitmaster-Wert angezeigt. Das ausgewählte Profil, welches über das Stift-Icon bearbeitet werden kann, beinhalten die Art des Aktors (SSR, FAN oder SERVO) und die DutyCycle-Grenzwerte.  

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Web%20GUI/Pitmaster-manual.png" alt="Pitmaster:manual" width="700">
<br><br/>

Wichtig ist, das der richtige Aktor ausgewählt ist, ansonsten kann dieser nicht ordnungsgemäß angesteuert werden.

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Web%20GUI/Pitmaster-Aktoren.png" alt="Pitmaster:Aktoren" width="700">
<br><br/>

Mit den DutyCycle-Grenzwerten wird der Pitmasterwert relativ begrenzt. Je nach verwendeten Aktor haben die DutyCycle-Grenzwerte einen unterschiedlichen Einfluss auf das Pitmaster-Signal am Pitmasterausgang deines WLANThermo. 

* SSR: Das Pitmaster-Signal für ein Solid-State-Relais basiert auf einem PWM-Signal mit einer Frequenz von 1/2 Hz. Der Pitmasterwert beeinflusst die HIGH-Zeit des PWM-Signals von 0 - 2 Sekunden, entspricht 0 - 100%. Eine Beschränkung des Pitmaster-Signals über die DC-Werte wirkt sich somit direkt auf die HIGH-Zeiten des PWM-Signals aus. Ein Herabsetzen des DCmax-Wertes von 100% auf 90% beschränkt somit die maximale HIGH-Zeit des Signals auf 1,8 Sekunden. Somit kann die maximale Leistung des am SSR angeschlossenen Aktors beschränkt werden. Ein Heraussetzen des DCmin-Werts ereugt wiederum eine Mindestleistung am Aktor, auch wenn der Pitmasterwert 0% beträgt.
* FAN: Das Pitmaster-Signal für einen Lüfter basiert auf einem PWM-Signal mit einer Frequenz von 4000 Hz. Wird der Lüfter über einen mit der Nano verbundenen Cuboid betrieben beeinflusst der Pitmasterwert die Spannung am Lüfter zwischen 0 - 12V, entspricht 0 - 100%. Eine Beschränkung des Pitmaster-Signals über die DC-Werte wirkt sich somit auf die Mindest- und Maximalspannung am Lüfteranschluss aus. Handelsübliche Lüfter benötigen eine Mindestspannung von 3V, weshalb der DCmin-Wert im Normalfall nicht niedriger gewählt werden sollte. Ein Herabsetzen des DCmax-Wertes senkt die Maximalspannung bei einem Pitmasterwert von 100%. Die meisten Lüfter laufen mit DCmin = 25% und DCmax = 100% in einem ordenlichen Betrieb.
* SERVO: Das Pitmaster-Signal für einen Servo basiert auf einem PWM-Signal mit einer Frequenz von 50 Hz. Der Pitmasterwert beeinflusst die Impulslänge des PWM-Signals von 550 - 2250 Mikrosekunden, entspricht 0 - 100%. Eine Beschränkung des Pitmaster-Signals über die DC-Werte wirkt sich somit direkt auf Impulslänge des PWM-Signals aus. Bei einem Servo-Profil können anstelle von Prozentwerten auch Impulslängen, falls bekannt, zwischen 550 und 2250 Mikrosekunden in die DutyCycle-Felder eingetragen werden. Nach dem Speichern des Profils berechnet dein WLANThermo die Grenzwerte selbstständig in Prozentwerte um. Mit Hilfe der DC-Werte können somit die Endlagen des Servos eingestellt werden. Es sollte beachtet werden, dass die DC-Werte nicht über den realen Impulsgrenzen des Servos liegen dürfen, da sonst die Endlagen nicht mehr erreicht werden können. Eine Umkehr der Servo-Bewegungsrichtung kann durch das Vertauschen der DC-Werte erreicht werden.

Sind die DutyCycle-Werte für einen Aktor noch nicht bekannt, so können sie mit Hilfe des DutyCycle-Tests herausgefunden wrden. Die beiden Icons in den DC-Feldern lassen den Pitmasterausgang für 10 sec mit dem eingebenen Wert laufen, so können neue Grenzwerte getestet werden. Es ist zu beachten, das beim Testen der DCmin-Grenze für einen Lüfter zuerst ein Boost von 1 Sekunde durchgeführt wird, bevor der eingestellte DCmin-Wert angesteuert wird. Beim Test der DC-Werte für einen Servo wiederum wird der Servo jeweils zuerst in die Mittelstellung verfahren, bevor die durch den DC-Wert vorgegebene Endlage angesteuert wird. 

Um Änderungen am Profil zu speichern, muss der Button "Speichern" gedrückt werden, das Webinterface leitet dich dann automatisch zurück zur Pitmaster-Seite. Verlässt du die Profil-Seite mit dem "Zurück"-Button, so wird nicht gespeichert. Gestarte wird der Pitmaster erst, wenn auch die Pitmaster-Seite gespeichert wurde. Bei "Zurück" wird die Änderung verworfen. 

Der Modus "manual" wird über einen Neustart des WLANThermo aufrechterhalten. Der Pitmaster muss also aktiv beendet werden, damit er seine Arbeit einstellt.


**auto**: entspricht einer klassischen Regelung: Hier wird kein Steuersignal sondern eine Solltemperatur und ein Kanal vorgegeben; anhand der PID-Werte berechnet dein WLANThermo den Pitmaster-Wert selbsständig. Nach dem Start erscheint im OLED ein P, außerdem werden Solltemperatur und Pitmaster-Wert angezeigt. Beim Öffnen des ausgewählten Profils werden nun auch die für die Berechnung des Pitmasterwerts zugrunde liegenden PID-Werte angezeigt. Falls spezielle PID-Werte zu deinem System schon bekannt sind, können diese dort eingetragen werden. Andernfalls stellen die Werte der Standardprofile eine gute Basis für ein gutes Regelverhalten da. 

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Web%20GUI/Pitmaster-auto.png" alt="Pitmaster:auto" width="700">
<br><br/>

Der Modus "auto" wird über einen Neustart des WLANThermo aufrechterhalten. Der Pitmaster muss also aktiv beendet werden, damit er seine Arbeit einstellt.

**autotune**: Dein WLANThermo kann sich die PID-Werte eines Systems auch selbstständig berechnen. Allerdings muss das System dafür vorbereitet sein. Zum einen sollten die DC-Werte des Aktors bekannt und im Profil eingestellt sein. Zum anderen sollte das System auf Regelbarkeit getestet sein. 
PID-Werte werden im Modus "autotune" im Profil nicht angezeigt, diese werden ja erst berechnet. 

<img src="https://github.com/WLANThermo-nano/WLANThermo_nano_Manual/blob/master/Pictures/Bilder%20f%C3%BCr%20Web%20GUI/Pitmaster-autotune.png" alt="Pitmaster:autotune" width="700">
<br><br/>

Als Solltemperatur sollte eine Temperatur gewählt werden, die recht mittig im späteren Betriebstemperaturbereich liegt. Des Weiteren sollte das Sportgerät bereits gezündet worden sein, es sollte aber noch nicht auf Solltemperatur sein. Bei einem Holzkohlegrill sollte die Glut aber soweit ausgebildet sein, dass sie einen Eingriff des Lüfters auch aushält. Ist soweit alles vorbereitet kann der Autotune-Prozess gestartet werden. Je nach System kann der ein paar Minuten oder aber auch Stunden dauern. Der Start des Autotune wird auf dem OLED mit einen Hinweis dokumentiert. Ist dieser bestätigt wird zusätzlich zum Temperaturwert ein "A" angezeigt. Anhand der Numer (0-5) dahinter, kann man sehen, in welchem Zyklus sich der Autotune befindet. Der Autotune führt 5 Zyklen durch. Beim ersten Zyklus (0) wird versucht von der aktuellen Temperatur (meist Umgebungstemperatur beim Start des Sportgeräts) die Solltemperatur so schnell wie möglich zu erreichen. Aus diesem Zyklus werden später die K_a-Werte berechnet. Ist die Solltemperatur überschritten, führt der Autotune-Prozess vier weitere Zyklen (1-5) um die Solltemperatur aus, dabei werden die K-Werte stetig verbessert. Ist der Autotune beendet, erscheint wieder ein Hinweis auf dem OLED und die berechneten K-Werte werden ins Profil gespeichert. Ansehen kann man sie sich, wenn man den Modus "auto" auswählt und sich das gewählte Profil ansieht. Sollte warum auch immer die Solltemperatur innerhalb von 1h nicht erreicht werden können, so bricht der Autotune-Prozess ab (Hinweis im OLED, es wird nicht gepeichert). Auch bei Überschreiten der Solltemperatur um 40°C wird abgebrochen oder wenn kein Fühler am ausgewählten Kanal angesteckt ist. Ansonsten kann man auch manuell abbrechen, indem ein anderer Modi ausgewählt und gespeichert wird. 

HINWEIS: Die berechneten Werte sollten immer kritisch hinterfragt werden, der Autotune reagiert auf alle Störungen während des Prozesses, sodass natürlich auch Fehlberechnungen möglich sind.
