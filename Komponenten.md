ALs Komponenten kommt die S7-1200 von Siemens zum Einsatz.
(Weil es gerade da war, zum Visu ein 4" Panel von ESA, die recht preisgünstig sind.
Die Kopplung erfolgt über Modbus, da ich das mal testen wollte.) RS485 Modul ausgebaut. 
3,7" ESA SC-Panel mit Ethernet eingebaut, Kopplung zur S7 direkt.
Ist mir aber doch zu klein. Also wieder Austausch.
Ist auf ein KTP400 2.Generation umgebaut worden und läuft zufriedenstellend. Modusteile aus dem Programm entfernt.
Webserver auf CPU aktiviert und Webvisu ergänzt.
Archiv für 4 Temperaturen ergänzt, wird auf USB-Stick am Panel als *.csv abgelegt.

Die CPU ist eine 1212 DC/DC/DC, da ich alle Pumpen über PWM ansteuere.
Für die Analogwerte kommt ein AI8 Modul für TC hinzu, das die TC Typ K der Heizungsanlage einliest.
Ausserdem gibt es ein AI4 Modul 4-20mA, was für die Brunnenanlage und für die Aussentemperatur und Feuchte zuständig ist.
Damit wird der 230V AC Bereich wie Mischer über Koppelrelais und die Pumpen über Triac Module angebunden.