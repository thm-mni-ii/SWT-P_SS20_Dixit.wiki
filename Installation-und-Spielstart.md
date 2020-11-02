## Installation
Um das Spiel zu starten, muss man sich unseren [Release](https://github.com/thm-mni-ii/SWT-P_SS20_Dixit/releases/tag/v1.0.0) für die gewünschte Plattform herunterladen und dem Games-Odner des [Framework-Release](https://github.com/thm-mni-ii/SWT-P_SS20_Framework/releases) hinzufügen.

## Spielstart
### Über das Framework
Auf dem Campus des Frameworks das Spiel "Qusicit" suchen und einfach beginnen.
![Framework](https://github.com/thm-mni-ii/SWT-P_SS20_Dixit/blob/master/Documentation/Screenshots/Game/framework.png)

### Ohne Framework
Um das Spiel außerhalb des Frameworks zu spielen, kann man diese nachstellen. Dazu muss die Ordnerstruktur beachtet werden und eine Mockup-Datei mit dem Titel "Info.txt" mit dem Spielinfos angelegt werden.

#### Ordnerstruktur
* `Framework`
  * `Windows` oder `Linux` oder `Mac`
    * hier liegt die `Info.txt`
* `Games`
  * `Quiscit`
    * `Windows` oder `Linux` oder `Mac`
      * hier liegt unser Release
####  Mockup-Datei
Für einen Hostspieler könnte die Info.txt wie folgt aussehen:

```
{
  "gameInfo": {
    "Question Set": "0",
    "Rounds": "3",
    "Answer Time": "20",
    "Picking Time": "20",
    "playerAmount": 2,
    "ip": "<your ip-address>"
  },
  "playerInfo": {
    "name": "Max",
    "isHost": true
  }
}
``` 

Für einen Spieler könnte die Info.txt wie folgt aussehen:

```
{
  "gameInfo": {
    "Question Set": "0",
    "Rounds": "3",
    "Answer Time": "20",
    "Picking Time": "20",
    "playerAmount": 2,
    "ip": "<your ip-address>"
  },
  "playerInfo": {
    "name": "Max",
    "isHost": false
  }
}
```