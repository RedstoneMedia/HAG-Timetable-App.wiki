
# Die Hauptseite
Die Hauptseite zeigt den Stundenplan in einer **Tabelle** an. \
Dabei korrespondieren die Spalten mit den **Wochentagen** und die Zeilen mit den Stunden, also der **Zeit**.

Die **aktuelle** Stunde (Hier grün markiert) kann vereinfacht gefunden, indem die Spalte des aktuellen Wochentags (z. B. Freitag) und die Ziele der aktuellen Schulstunde (z. B. 1), welche in der App farblich **hervorgehoben** sind, weiterverfolgt werden.

<img src="https://user-images.githubusercontent.com/34373974/160010917-85f96a9e-cc25-40e3-8d9c-043979a5c2d6.jpg" width="250" align="center">
<img src="https://user-images.githubusercontent.com/34373974/160131871-565fcd53-2b37-4d29-af8c-a1c21af4a844.png" width="250" align="top">

## Informationen einer Stunde

Die wichtigsten Informationen einer **normalen** Stunde sind direkt in der Tabelle angegeben diese haben folgende Reihenfolge: <img src="https://user-images.githubusercontent.com/34373974/160013068-0eb77698-c33b-403b-877b-1024be04c3e3.jpg" width="63" align="right">
1. Der Name des Fachs oder Kurs
2. Der Raum
3. Das Kürzel des Lehrers

Wenn eine **Änderung** im Verlegungsplan vorhanden ist, gibt es 4 Informationen: <img src="https://user-images.githubusercontent.com/34373974/160015933-c6952efa-f741-4b1d-a9ec-d7b08e6f1761.jpg" width="63" align="right">
1. Der Name des originalen Fachs oder Kurs 
1. Der neue Name des Fachs oder Kurs
2. Der Raum
3. Das Kürzel des Lehrers

Ein "**---**" bedeutet in diesem Fall, das diese Information im Vertretungsplan **nicht vorhanden** ist oder nichts ist

### Detaillierte Informationen

Um mehr Informationen einer Stunde einzusehen, muss auf die **Stunde getippt** werden, wodurch sich ein Pop-up mit mehr Informationen öffnet:

<img src="https://user-images.githubusercontent.com/34373974/160165163-1419115e-1887-46a6-b6f0-137c463de726.jpg" width="450" align="center">

Dies Pop-up enthält im Fall von einer **Normal** stattfindenden Stunde, bis auf den optionalen "Text", **keine** neuen Informationen, **außer** wenn mehrere Stunden an einem Zeitpunkt stattfinden (Das sollte normalerweise nicht passieren, außer wenn die Fächer falsch eingestellt wurden)

Wenn die Stunde, jedoch durch **Änderungen** im Vertretungsplan beeinflusst ist, **lohnt** es sich durchaus das Pop-up zu **öffnen**, da mehr Informationen, wie der Original-Lehrer, Original-Raum oder Vertretungs-Text, vorhanden sind, welche nicht auf der Hauptseite zu finden sind, aber trotzdem relevant sein können.

## Zustände einer Stunde
- Akzentfarbe (Grün 🟩 / Blau 🟦): Die Stunde findet **normal** statt
- Rot 🟥: Es gibt **Veränderung** im Vertretungsplan zu dieser Stunde z. B. eine Raumänderung
- Grau: Die Stunde **fällt aus**.

Die Farben der Zustände können manuell in den Einstellungen verändert werden.

## Einstellungen

Um, die [Einstellungen](Einstellungen) zu **öffnen**, muss auf das **Zahnrand** in der oberen rechten Ecke **getippt** werden.
<img src="https://user-images.githubusercontent.com/34373974/160169525-e1e356bd-9085-4bb5-ae7f-5a9e6a0f0c20.png" width="350" align="right">

## Der Wochenkalender
Der Wochenkalender zeigt **nur** Daten an, wenn die App auf diese Zugriff hat. \
Das bedeutet, dass die App mit IServ verknüpft werden **muss**, damit der Wochenkalender funktioniert.

<img src="https://user-images.githubusercontent.com/34373974/160158428-c57c4fb4-8553-4778-a66a-2d0e236e3c77.png" width="500" align="right">
Die Kopfzeile der Tabelle zeigt an, ob sich an diesem Tag ein Eintrag im Kalender befindet.

Hierbei ist die Hintergrundfarbe, des Tages, **leicht dunkler** gegenzeichnetet, wenn ein Eintrag vorhanden ist.

Die Einträge eines Tages können **geöffnet** werden, indem auf den **Tag**, in der Kopfzeile, **getippt** wird, wodurch sich ein Pop-up öffnet:

<img src="https://user-images.githubusercontent.com/34373974/160159275-b8b7569e-b380-42e1-acb3-217421602a54.png" width="250" align="center">

Die Einträge korrespondieren dabei mit den Einträgen in dem **IServ Kalender**:

<img src="https://user-images.githubusercontent.com/34373974/160159699-6cf988a3-7df7-46f5-aab3-ac29023d5969.png" width="700" align="center">

### Bedeutung der Kalendertypen

Der Typ des Eintrags bedeutet aus welchem Kalender der Eintrag stammt. \
Dabei gibt es folgende Typen:

-------------------------------------------------------------------------------------------------------------------------------
| Name       | Bedeutung                                                                   | Autorisierung                    |
|------------|-----------------------------------------------------------------------------|----------------------------------|
| Aufgabe    | Abgabe einer Aufgabe aus dem Aufgabenmodul                                  | Plugin Link in Kalender Optionen |
| Feiertag   | Ein Feiertag oder Ferien (Graut zusätzlich die ganze Spalte an dem Tag aus) | Plugin Link in Kalender Optionen |
| Öffentlich | Öffentliche Einträge von der Schule, die für alle Gelten (z. B. Testtag)    | Plugin Link in Kalender Optionen |
| Klasse     | Einträge, die nur für die Klasse des Nutzers gelten                         | IServ Logindaten                 |
| Schüler    | Einträge, die nur für Schülern relevant sind (Selten genutzt)               | IServ Logindaten                 |
| Persönlich | Einträge, die selber von dem Nutzer auf IServ erstellt wurden               | Keine Autorisierung erforderlich |
-------------------------------------------------------------------------------------------------------------------------------

# Einstellungen
[Einstellungen](Einstellungen)