## UseCase-Diagramm für den Ablauf einer Runde

![Use Case of One Round](https://github.com/thm-mni-ii/SWT-P_SS20_Dixit/blob/master/Documentation/UseCaseDiagrams/useCaseGame.png)

### Antwortsammelphase
|   |   |
|---|---|
|Ziel                | Verschiedene falsche Antworten sollen am Ende gespeichert worden sein |
|Beschreibung        |  Der Spieler hat eine bestimmte Zeitspanne um sich seine Antwort auszudenken und abzugeben. |
|Akteure             | Jeder Spieler |
|Vorbedingungen      | Die Frage muss angezeigt werden und ein Antwortfeld muss vorhanden sein.  |
|Nachbedingungen     | Die ausgewählte Anwort muss gespeichert sein.|
|Auslösendes Ereignis|Beginn der Runde|
|Ablauf              |Standardablauf: <br>  * der Spieler denkt sich eine Antwort aus in gibt sie im dafür vorgesehenen Feld ein <br>* der Spieler klickt auf ein Abgebenfeld <br> Spezialfall:<br>* der Spieler hat in der vorgesehenen Zeit ein unvollständige Antwort abzugeben <br>* unvollständige Abgabe (?) <br> Spezialfall:<br>* der Spieler hat in der vorgesehenen Zeit keine Antwort abgegeben<br>* Minuspunkte (?)|

### Auswahlphase
|   |   |
|---|---|
|Ziel                | Der Spieler wählt eine Antwort aus |
|Beschreibung        | Der Spieler hat eine bestimmte Zeitspanne um eine (die richtige) Antwort auszuwählen. |
|Akteure             | Jeder Spieler |
|Vorbedingungen      | Alle zuvor eingetragenen falschen Antworten liegen als Daten vor und die richtige Antwort wird vom System zur Verfügung gestellt. |
|Nachbedingungen     | Der Spieler hat eine Antwort ausgewählt, zu jedem Spieler wird die Antwort gespeichert|
|Auslösendes Ereignis|Ende der Antwortsammelphase|
|Ablauf              | Standardablauf: <br>* Alle zuvor eingetragenen falschen Antworten und die vom System zur Verfügung gestellte richtige Antwort werden angezeigt<br>* der Spieler klickt (mit der Maus oder Tastaturauswahl) auf eine Antwort<br>* diese Antwort wird vom System hervorgehoben und gespeichert<br>Spezialfall:<br>* Alle zuvor eingetragenen falschen Antworten und die vom System zur Verfügung gestellte richtige Antwort werden angezeigt<br>* der Spieler wählt in der vorgesehenen Zeit keine Antwort aus<br>* keine Antwort wird hervorgehoben und eine leere oder keine gespeichert|


### Auswertungsphase
|   |   |
|---|---|
|Ziel                | Jeder Spieler bekommt seine Punkte angezeigt und eine Rangliste wird erstellt |
|Beschreibung        | Die abgegebenen Antworten werden ausgewertet und Punkte dazu erstellt. |
|Akteure             | System |
|Vorbedingungen      | Alle Daten sind vorhanden (welcher Spieler, welche Antwort ausgewählt hat und welche die korrekte ist). |
|Nachbedingungen     | Die gesamten Punkte der jeweiligen Spieler werden gespeichert (Rundenweise Aktualisierung)|
|Auslösendes Ereignis|Ende der Auswahlphase|
|Ablauf              | Standardablauf: <br>* das System errechnet die Punkte aus den vorhanden Daten:<br>** für die richtige Antworten erhält ein Spieler (?) Punkte<br>** für jeden anderen Spieler der auf die eigene Antwort tippt, erhält der Spieler (?) Punkte<br>** Sind die Punkte Frameworkabhänig (?) wenn ja, was wären angemessene Punkte|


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


### Spiel
|   |   |
|---|---|
|Ziel                | Ein Spiel wird absolviert und alle Ergebnisse gespeichert|
|Beschreibung        | Eine Runde wird mit den drei Phasen Antwortsammelphase, Auswahlphase und Auswertungsphase durchlaufen |
|Akteure             | Alle Spieler, System |
|Vorbedingungen      | Keine |
|Nachbedingungen     | Die Ergebnisse festgehalten|
|Auslösendes Ereignis| Start eine Spielss|
|Ablauf              | noch unklar ...|

Möglicher Ablauf:
* Spiel mit Name, Rundenanzahl (?) (oder nach jeder Runde Frage nach neuer?), Anzahl der Spieler (?) wird erstellt
* Leute treten dem Spiel beitreten
* Spiel wird mit den Anzahl der Runden durchlaufen
* Spielabschluss: Ranking wird angezeigt und ein neues Spiel kann am selben Tisch gestartet werden (?)


Allgemein in welchem "Rahmen" soll das Spiel stattfinden (?)
* Spieler betritt Dixit-Raum
* Spieler wählte oder erstellt Unterraum (Tisch)
* Kann man einem Tisch nur beitreten wenn gerade kein Spiel stattfindt (?) oder was passiert wenn am einem bestehenden Spiel betritt?
* An einem Tisch kann immer nur ein Spiel gleichzeitig stattfinden
* Wer startet ein Spiel (?) gibt es eine Warte-auf-andere-Spieler-Phase (?)
* gibt es offene und geschlossene Räume (?)


![Use Case Room](https://github.com/thm-mni-ii/SWT-P_SS20_Dixit/blob/master/Documentation/UseCaseDiagrams/useCaseRoom.png)
