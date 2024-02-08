Dieses Widget für iOS zeigt an, wie hoch die Regenwahrscheinlichkeit in den nächsten 24 Stunden in Stuttgart-Vaihingen ist. Dabei zeigt ein großes Indikator-Symbol auf den ersten Blick an, ob es voraussichtlich regnen wird. Außerdem gibt es noch eine kurze grobe textuelle Wetterbeschreibung und es wird die Anzahl der Sonnenstunden des aktuellen Tages angezeigt. Außerdem gibt es ein Tag- und ein Nachtfarbschema.

# Quellcode in GitHub-Repository
https://github.com/afellow82/Scriptable-Widget-Regen-Vaihingen

# Screenshot
<img width="285" alt="grafik" src="https://github.com/afellow82/Scriptable-Widget-Regen-Vaihingen/assets/76851912/a921d9e9-5e04-441a-ade8-21e93643d556">
 
# Handbuch

## Grenzwert konfigurieren
Der Grenzwert für das Umschalten von grün auf rot kann als Variable (gwRW) gepflegt werden. Standard sind "50%".  
`// Definition Grenzwert für Regenwahrscheinlichkeit`  
`let gwRW = 50;`

## Farbschemas
Die Farben können als Variablen festgelegt werden.  
`//Definition Farbschema für Symbole und Text`  
`let lightColor = Color.black()`  
`let darkColor = Color.white()`  
`let dynColor = Color.dynamic(lightColor, darkColor)`

`// Farben Hintergrund definieren`  
`let hghelloben = new Color('#D8F6CE');`  
`let hghellunten = new Color('#CEECF5');`  
`let hgdunkel = Color.black();`  
`let hgfarbeoben = Color.dynamic(hghelloben, hgdunkel);`  
`let hgfarbeunten = Color.dynamic(hghellunten, hgdunkel);`  
`let g = new LinearGradient();`  
`g.locations = [0,1];`  
`g.colors = [`  
  `// Definition Werte durch die Kinder`  
  `//new Color('#D8F6CE'),`  
  `//new Color('#CEECF5')`  
  `hgfarbeoben,`  
  `hgfarbeunten`  
  `];`  

## Speicherung Wetterdaten im Array
Beispielbefüllung Array wetterdaten mit Tageszeit, Regenwahrscheinlichkeit und Wetterbeschreibung:
* [1] = Abends
* [2] = 30
* [3] = leicht bewölkt
* [4] = Nachts
* [5] = 20
* [6] = bewölkt
* [7] = Morgens
* [8] = 30
* [9] = sonnig
* [10] = Mittags
* [11] = 0
* [12] = klar

## Auto-Update
Es wurde eine Auto-Update-Funktion (https://github.com/linusmimietz/Scriptable-Auto-Update) aufgebaut, bei dem der Quellcode automatisch einmal täglich aus dem GitHub-Repository geladen wird. 

# Bekannte Einschränkungen / Bugs
* Dynamisches Wetterbild liegt in der Quelle als SVG-Datei vor. Diese wird von Scriptable nicht unterstützt. Daher ist bisher kein Laden und Anzeigen des Bildes möglich.

# Ideen weitere Ausbaustufen
* Caching der HTML-Daten für 30 Minuten