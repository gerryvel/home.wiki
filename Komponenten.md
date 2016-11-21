ALs Komponenten kommt die S7-12xx4 plus Panel von Siemens zum Einsatz.

V1.0: (Weil es gerade da war, zum Visu ein 4" Panel von ESA, die recht preisgünstig sind.
Die Kopplung erfolgt über Modbus, da ich das mal testen wollte.)
RS485 Modul ausgebaut. 

V1.1: Ein 3,7" ESA SC-Panel mit Ethernet eingebaut, Kopplung zur S7 direkt.
Ist mir aber doch zu klein. Also wieder Austausch.

V1.2: Ist auf ein KTP400 2.Generation umgebaut worden und läuft zufriedenstellend. Modbusteile aus dem Programm entfernt.

Webserver auf CPU aktiviert und Webvisu ergänzt.
Archiv für 4 Temperaturen ergänzt, wird auf USB-Stick am Panel als *.csv abgelegt.

V1.3 Pelletsacksilo im Schuppen ergänzt, deswagen nun eine Pelletförderung mit Saugsystem: austausch ser CPU und Update auf S7-1214

Die CPU ist eine 1214 DC/DC/DC, da ich alle Pumpen über PWM ansteuere.
Für die Analogwerte kommt ein AI8 Modul für TC hinzu, das die TC Typ K der Heizungsanlage einliest.
Ausserdem gibt es ein AI4 Modul 4-20mA, was für die Brunnenanlage und für die Aussentemperatur und Feuchte zuständig ist.
Damit wird der 230V AC Bereich wie Mischer über Koppelrelais und die Pumpen über Triac Module (PWM) angebunden.