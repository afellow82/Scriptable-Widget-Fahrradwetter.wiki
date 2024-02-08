# Quellcode in GitHub-Repository
https://github.com/afellow82/Scriptable-Widget-Fahrradwetter

# Screenshots
<img width="250" alt="grafik" src="https://github.com/afellow82/Scriptable-Widget-Fahrradwetter/assets/76851912/f3e3ba11-ba16-49d9-98b8-a80d3990f5e9">

# Handbuch
Die Grenzwerte für das Ampelsystem können als Variablen (z. B: „gwrwg“ für Grenzwert Regenwahrscheinlichkeit gelb) definiert werden.

In Abhängigkeit von den Grenzwerten färben sich die ausgelesenen Zahlenwerte gelb oder rot ein.

Das große Symbol („Antwortsymbol“) hat folgende Zustände:
•	Rotes Auto bzw. rote Bahn (Wenn mindestens ein Wert rot ist.)
•	Gelbes Fahrrad (Wenn kein Wert rot und mindestens ein Wert gelb ist.)
•	Grünes Fahrrad (Wenn kein Wert gelb oder rot ist.)

Weitere zentral definierte Variablen:
•	Zeiträume im wetterdatenarray
•	Schriftgröße in Tabelle
•	Symbol für Folgetagindikatoren
•	Farben für Text im Hell- und Dunkelmodus

Es gibt ausschließlich den Parameter „Jens“, mit welchem der Benutzer auf „Jens“ umgestellt wird und sich damit die Zeiträume und Wegstrecke verändern.

Beim Standardbenutzer Eva wird ein Herz mit angezeigt.

Die Folgetagindikatoren (Kalendersymbol) zeigen für die ersten drei Zeilen mit den Zeiträumen an, dass der Zeitraum am heutigen Tag bereits vorbei ist. Wenn auch der vierte Zeitraum bereits am Folgetag liegt werden keine Folgetagindikatoren in der Tabelle angezeigt, sondern oben in der Kopfzeile neben dem Datum.

Wenn auf der Webseite als Regenmenge „<0,1 l/m2“ angegeben ist, wird im Widget daraus „0,1 l/m2“ gemacht.
Ideen weitere Ausbaustufen
•	Hintergrund mit leichtem Farbverlauf festlegen (Inhalt muss im Hell- und Dunkelmodus noch gut sichtbar sein!)
•	Umstellung „Regenmengen extrahieren“ auf Funktion, Eingabeparameter: Zeitraum (z. B. array[1]) und Zielfeld Regenmenge (z. B. array[3])
Bekannte Einschränkungen / Probleme
•	<Keine>
Logik (Ampel)
•	Ampelsystem (Grenzwerte konfigurierbar)
•	Zuerst Test auf Rot, dann auf Gelb, wenn nichts gefunden grün
•	Grün:
o	alle RW unter 50%
o	alle Mengen 0 l/qm
o	Temp > 6°C
•	Gelb:
o	mindestens eine RW größer gleich 50%
o	jede Menge unter 0,5 l/qm
o	3°C < Temp <= 6°C 
•	Rot: 
o	Mindestens eine RW größer gleich 90%
o	mindestens eine Menge größer gleich 0,5 l/qm
o	Temp < 3°C
Array wetterdaten
•	[1] bis [10] für ersten Zeitraum reserviert
•	[11] bis [20] für zweiten Zeitraum reserviert usw.
•	Zusammengehörige Daten
o	[1] Zeitraum als String (z. B. „07 – 08 Uhr“)
o	[2] Regenwahrscheinlichkeit als Integer (z. B. „20“)
o	[3] Regenmenge als Fließkommazahl (z. B. „0.1“)
o	[4] Temperatur als Integer (z. B. „7“)
o	[5] bis [10] Reserve
Entwicklung
Ziele
•	Widget beantwortet Frage „Kann man heute mit dem Fahrrad zur Arbeit fahren?“
•	Antwort als Symbol: grünes Fahrrad, gelbes Fahrrad, rotes Auto
•	Anzeige oben: Ort, Tagesdatum
•	Anzeige unten (4 Zeilen):
o	Zeitraum (z. B. „07 - 08 Uhr“)
o	Regenwahrscheinlichkeit (z. B. „100%“)
o	Regenmenge (z. B. „10,3 l/qm“)
o	Temperatur (z. B. „6°C“)
•	Werte werden je nach Grenzwert grün, gelb oder rot eingefärbt
•	Widget verlinkt auf Wetterseite
•	Grenzwerte als Variablen definieren
•	Indikator (z. B. Bogenpfeil) für Visualisierung Folgetag
•	Ein Parameter „Jens“ um die Standardwerte für Zeiträume zu überschreiben
o	Eva (Standardwerte): 6-7,7-8,14-15,15-16
o	Jens (Parameter): 7-8,8-9,16-17,17-18 
•	Größe: Medium
Entwurf Design Widget (grünes Fahrrad)
 
Datenquellen
•	Datenquelle für Wetterdaten: https://www.wetter.com/deutschland/stuttgart/vaihingen/DE0010287103.html
•	Fester Text für „Stuttgart-Vaihingen“, Tagesdatum
•	Zeiträume als String-Variablen


