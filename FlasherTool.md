Hier findest du eine kurze Anleitung, wie du ein Software-Update mit Hilfe des FlasherTools durchführst.

1. Als erstes verbindest du dein WLANThermo Nano per USB-Kabel mit einem Windows-PC. Bei neuen Windows-Versionen sollte sich der notwendige USB-Treiber selbst installieren (dauert meist so eine Minute). Wenn das nicht klappt, dann findest du [hier](https://github.com/WLANThermo-nano/WLANThermo_nano_Software/wiki/USB-Treiber) den Link zum Treiber-Download.
1. FlasherTool-Zip entpacken und im Ordner das WLANThermoFlasherTool öffnen.
1. Zum Flashen der Firmware wählst du nun den COM-Port aus, mit dem das USB-Kabel von der Nano verbunden ist.
1. Dann wählst du die Firmware "nano_v1.0.4.bin" über den Button mit den ... aus, liegt im entpackten Ordner
1. Jetzt "Flashing"-Button drücken
1. Wenn alles richtig verbunden ist, sollte im Dialogfeld nun ein Fortschrittsverlauf zu sehen sein, der mit einem "Done!" endet.
1. Schritte 4 - 6 wiederholen, aber dieses mal den Haken bei "SPIFFS" setzen und als File "spiffs_v1.0.4.bin" auswählen.
1. Wenn das Update installiert ist, dein Nano vom USB-Port abziehen und wieder anstecken, nun sollte es mit der neuen Software-Version laufen.