# Beschreibung mit Version 2.00 veraltet
# Widget "Fahrradwetter"

Das iOS-Widget "Fahrradwetter" zeigt Regenwahrscheinlichkeit, Regenmenge und Temperatur in bestimmten Zeitslots (Hinfahrt zur Arbeit und Rückfahrt nach Hause) an. Dabei unterscheidet es zwischen den Nutzern "Eva", "Jens" und "Tom" (gesteuert über Parameter). Je Benutzer sind spezifische Zeiten, Wegziele und Symbole (unterschiedliche Verkehrsmittel als Alternative zum Fahrrad) hinterlegt.

Eine Logik wertet mittels bestimmter konfigurierbarer Grenzwerte aus, ob das Fahrradfahren zur Arbeit empfohlen wird. Ein Symbol zeigt die Empfehlung direkt an.

Wenn ein Zeitslot für einen Tag verstrichen ist, dann wertet das Widget bereits die Daten des Folgetages aus. An einem Indikatorsymbol erkennt man, ob sich die Werte noch auf den aktuellen Tag oder bereits auf den Folgetag beziehen.
Im obersten Teil des Widgets werden die betrachtete Wegstrecke, das Tagesdatum, die Zeit des Datenabrufes und ggf. das Indikatorsymbol angezeigt.

# Quellcode in GitHub-Repository

https://github.com/afellow82/Scriptable-Widget-Fahrradwetter

# Screenshots

<img width="250" alt="grafik" src="https://github.com/afellow82/Scriptable-Widget-Fahrradwetter/assets/76851912/f3e3ba11-ba16-49d9-98b8-a80d3990f5e9">

# Handbuch

## Grenzwerte

Die Grenzwerte für das Ampelsystem können als Variablen (z. B: "gwrwg" für Grenzwert Regenwahrscheinlichkeit gelb) definiert werden. In Abhängigkeit von den Grenzwerten färben sich die normalerweise grünen, ausgelesenen Zahlenwerte gelb oder rot ein.  
`// Definition Grenzwerte für Ampelsystem`  
`const gwrwg=50;`  
`const gwrwr=90;`  
`const gwrmg=0.1;`  
`const gwrmr=0.5;`  
`const gwtempg=6;`  
`const gwtempr=3;`

## Weitere zentral definierte Variablen

* Zeitslots im wetterdatenarray
* Schriftgröße in Tabelle
* Symbol für Folgetagindikatoren
* Farben für Text im Hell- und Dunkelmodus

## Parameter

Es gibt die Parameter "Jens" und "Tom", mit welchen der Benutzer umgestellt wird und sich damit die Zeitslots, die Wegstrecke sowie das Symbol verändern.

Beim Standardbenutzer Eva wird ein Herz mit angezeigt.

## Logik (Ampel)

* Ampelsystem (Grenzwerte konfigurierbar)
* Zuerst Test auf Rot, dann auf Gelb, wenn nichts gefunden grün
* Grün:
    * alle RW unter 50%
    * alle Mengen 0 l/qm
    * Temp > 6°C
* Gelb:
    * mindestens eine RW größer gleich 50%
    * jede Menge unter 0,5 l/qm
    * 3°C < Temp <= 6°C 
* Rot: 
    * Mindestens eine RW größer gleich 90%
    * mindestens eine Menge größer gleich 0,5 l/qm
    * Temp < 3°C

## Antwortsymbol

Das große Symbol („Antwortsymbol“) hat folgende Zustände:  
* Rotes Auto, roter Fußgänger bzw. roter Bus (Wenn mindestens ein Wert rot ist.)
* Gelbes Fahrrad (Wenn kein Wert rot und mindestens ein Wert gelb ist.)
* Grünes Fahrrad (Wenn kein Wert gelb oder rot ist.)

## Folgetagindikator

Die Folgetagindikatoren (Kalendersymbol) zeigen für die ersten drei Zeilen mit den Zeitslots an, dass der Zeitslot am heutigen Tag bereits vorbei ist. Wenn auch der vierte Zeitslot bereits am Folgetag liegt werden keine Folgetagindikatoren in der Tabelle angezeigt, sondern oben in der Kopfzeile neben dem Datum.

Wenn auf der Webseite als Regenmenge "<0,1 l/m2" angegeben ist, wird im Widget daraus "0,1 l/m2" gemacht.

## Array wetterdaten

* [1] bis [10] für ersten Zeitslot reserviert
* [11] bis [20] für zweiten Zeitslot reserviert usw.
* Zusammengehörige Daten erster Zeitslot (zweiter Zeitslot analog)
    * [1] Zeitslot als String (z. B. "07 – 08 Uhr")
    * [2] Regenwahrscheinlichkeit als Integer (z. B. "20")
    * [3] Regenmenge als Fließkommazahl (z. B. "0.1")
    * [4] Temperatur als Integer (z. B. "7")
    * [5] bis [10] Reserve

## Datenquelle

Als Datenquelle wird für alle Benutzer die folgende wetter.com Webseite vom Standort Stuttgart-Vaihingen ausgelesen.
https://www.wetter.com/deutschland/stuttgart/vaihingen/DE0010287103.html

## Auto-Update

Es wurde eine Auto-Update-Funktion (https://github.com/linusmimietz/Scriptable-Auto-Update) aufgebaut, durch welche der Quellcode automatisch einmal täglich aus dem GitHub-Repository geladen wird. 

Auf einem aufrufenden Gerät müssen iOS, iPadOS oder macOS und die App "Scriptable" installliert sein. Es muss das Script "Fahrradwetter Updater.js" dorthin als Datei kopiert werden und mit dem gewünschten Parameter als Widget aufgerufen werden.
<img width="321" alt="Bildschirmfoto 2024-09-08 um 20 51 03" src="https://github.com/user-attachments/assets/12980075-139a-4baf-a974-feba6cbe6197">

Das Script kopiert einmal täglich den Quellcode von https://github.com/afellow82/Scriptable-Widget-Fahrradwetter/blob/main/Fahrradwetter%20Auto%20Update.js. Dadurch können Änderungen durch Anpassung des zentralen Codes in GitHub auf alle Geräte ausgerollt werden, ohne auf die Geräte selbst zugreifen zu müssen.

# Bekannte Einschränkungen / Bugs

* Keine

# Ideen weitere Ausbaustufen

* Hintergrund mit leichtem Farbverlauf festlegen (Inhalt muss im Hell- und Dunkelmodus noch gut sichtbar sein!)