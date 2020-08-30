Um den Spielablauf gut planen und implementieren zu können, haben wir uns für die Entwickelung für ein UseCase Diagramm entschieden. Dabei haben wir alle Spielphasen mit der Beinutzerinteraktion und Sonderfällen festgehalten:

# UseCase-Diagramm für den Ablauf einer Runde

![Use Case of One Round](https://github.com/thm-mni-ii/SWT-P_SS20_Dixit/blob/master/Documentation/Diagramms/UseCaseDiagrams/useCaseGame.png)

### Antwortsammelphase
|   |   |
|---|---|
|Ziel                | Verschiedene falsche Antworten sollen am Ende gespeichert worden sein |
|Beschreibung        |  Der Spieler hat eine bestimmte Zeitspanne um sich seine Antwort auszudenken und abzugeben. |
|Akteure             | Jeder Spieler |
|Vorbedingungen      | Die Frage muss angezeigt werden und ein Antwortfeld muss vorhanden sein.  |
|Nachbedingungen     | Die ausgewählte Anwort muss gespeichert sein.|
|Auslösendes Ereignis|Beginn der Runde|
|Ablauf              |Standardablauf: <br>  * der Spieler denkt sich eine Antwort aus in gibt sie im dafür vorgesehenen Feld ein <br>* der Spieler klickt auf ein Abgebenfeld <br> -> erfolgreiche Abgabe <br><br> Spezialfall: Leere Antwort <br>* Der Spieler gibt eine leere Antwort ab <br> -> Fehlerhafte Abgabe <br><br> Spezialfall: Keine oder eine unvollständige Antwort <br>* der Spieler hat in der vorgesehenen Zeit nicht auf den Abgabebutton geklickt <br> -> Fehlerhafte Abgabe <br><br> Spezialfall: Richtige Antwort <br>* Ein Spieler gibt die richtige Antwort ein  <br> -> Fehlerhafte Abgabe <br><br><br> Erfolgreiche Abgabe: <br>  * die Antwort wird an das Spiel übermittelt <br> Fehlerhaft Abgabe: <br> * der Spieler erhält einen Minuspunkt

### Auswahlphase
|   |   |
|---|---|
|Ziel                | Der Spieler wählt eine Antwort aus |
|Beschreibung        | Der Spieler hat eine bestimmte Zeitspanne um eine (die richtige) Antwort auszuwählen. |
|Akteure             | Jeder Spieler |
|Vorbedingungen      | Alle zuvor eingetragenen falschen Antworten liegen als Daten vor und die richtige Antwort wird vom System zur Verfügung gestellt. |
|Nachbedingungen     | Der Spieler hat eine Antwort ausgewählt, zu jedem Spieler wird die Antwort gespeichert|
|Auslösendes Ereignis|Ende der Antwortsammelphase|
|Ablauf              | Standardablauf: <br>* Alle zuvor eingetragenen unterschiedlichen falschen Antworten und die vom System zur Verfügung gestellte richtige Antwort werden angezeigt<br>* der Spieler klickt (mit der Maus oder Tastaturauswahl) auf eine Antwort<br>* diese Antwort wird vom System hervorgehoben und gespeichert <br><br> Spezialfall: Keine Auswahl<br>* der Spieler wählt in der vorgesehenen Zeit keine Antwort aus <br>* keine Antwort wird hervorgehoben und eine leere oder keine gespeichert <br><br> Spezialfall: Mehrere Spieler haben die gleiche falsche Antwort abgeben <br> -> die mehrfache Antwort wird nur einmal angezeigt <br><br> Spezialfall: Nur eine oder keine falsche Antwort bleibt <br>* nur eine oder keine falsche Antwort bleibt übrig, da die restlichen leer oder gleich sind <br>* aber für die Auswahl werden min 2 vers. falsche Antwort + die richtige benötigt  <br> -> Auflösung der Runde <br><br><br>Auflösung der Runde: <br>* die richtige Antwort wird angezeigt, die Runde überspringen und keiner erhält Punkte |


### Auswertungsphase
|   |   |
|---|---|
|Ziel                | Jeder Spieler bekommt seine Punkte angezeigt und eine Rangliste wird erstellt |
|Beschreibung        | Die abgegebenen Antworten werden ausgewertet und Punkte dazu erstellt. |
|Akteure             | System |
|Vorbedingungen      | Alle Daten sind vorhanden (welcher Spieler, welche Antwort ausgewählt hat und welche die korrekte ist). |
|Nachbedingungen     | Die gesamten Punkte der jeweiligen Spieler werden gespeichert (Rundenweise Aktualisierung)|
|Auslösendes Ereignis|Ende der Auswahlphase|
|Ablauf              | Standardablauf: <br> * Richigte Anwort wird hervorgeheben <br> * Weiter-Button erscheint <br> * alle Spieler klicken weiter (notfalls mit Timer oder Kickoff) <br> * Ranking mit Punkten erscheint <br><br> Punkte: <br>* für die richtige Antworten erhält ein Spieler 3 Punkte<br>* für jeden anderen Spieler der auf die eigene Antwort tippt, erhält der Spieler einen Punkt <br><br> Spezialfall: Tipp auf eigene Antwort <br>* ein Spieler hat auf seine eigene Antwort getippt <br> -> der Spieler erhält einen Minuspunkt|


### Runde
|   |   |
|---|---|
|Ziel                | Eine Runde wird durchlaufen|
|Beschreibung        | Eine Runde wird mit den drei Phasen Antwortsammelphase, Auswahlphase und Auswertungsphase durchlaufen |
|Akteure             | Alle Spieler, System |
|Vorbedingungen      | Ein Spiel wurde gestartet |
|Nachbedingungen     | Eine Runde ist abgeschlossen und die Ergebnisse festgehalten|
|Auslösendes Ereignis| Start einer Runde|
|Ablauf              | Standardablauf: <br>* Antwortsammelphase<br>* Auswahlphase<br>* Auswertungsphase|


# UseCase-Diagramm für den Ablauf eines Spiels
Für den Ablauf eines Spieles hatten wir uns den folgenden Ablauf überlegt, doch im Laufe der Entwickelung stellt sich heraus, dass dies im Framework, aus dem das Spiel heraus gestartet wird, geregelt wird. Hier findet ihr trotzdem einen Überblick zu unseren Überlegungen, ebenfalls in Form eines UseCase Diagramms.

|   |   |
|---|---|
|Ziel                | Ein Spiel wird absolviert und alle Ergebnisse gespeichert|
|Beschreibung        | Eine Runde wird mit den drei Phasen Antwortsammelphase, Auswahlphase und Auswertungsphase durchlaufen |
|Akteure             | Alle Spieler, System |
|Vorbedingungen      | Keine |
|Nachbedingungen     | Die Ergebnisse festgehalten|
|Auslösendes Ereignis| Betreten des Dixit-Raums|
|Ablauf              | Standablauf: <br> * Spielkonfiguration mit Anzahl der Runden<br>* Spielstart <br> * Durchlauf der Runden <br> * Ranking <br>* Möglichkeit neues Spiel zu starten <br><br> Spezialfall: <2 Spieler <br>* die Mindestspieleranzahl von 2 ist nicht erreicht <br> -> Spiel kann nicht gestartet werden|


![Use Case Room](https://github.com/thm-mni-ii/SWT-P_SS20_Dixit/blob/master/Documentation/Diagramms/UseCaseDiagrams/useCaseRoom.png)
