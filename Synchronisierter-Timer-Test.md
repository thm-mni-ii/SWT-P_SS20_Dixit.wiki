## Relevante Assets
| Asset | Kinder | Besondere Komponenten |
| -------------  |:-------------:| ------------- |
| DummyPlayerCharacter | `-` | `NetworkIdentity` |
| Overlay | `TimerText` | `-` |
| TimerText | `-` | `Update Text (Script)` |
| Update Text (Script) | `-` | `-` |
| Timer | `-` | `Sync Timer (Script)`, `NetworkIdentity` |
| Sync Timer (Script) | `-` | `-` |

### DummyPlayerCharacter
Scheinbar nötig damit der Client ordentlich funktioniert.

### Overlay
Ein Overlay Canvas mit dem Textfeld `TimerText` in dem der aktuelle Timerwert von `Timer` angezeigt wird.

### TimerText
Ein Textfeld, das über `Update Text` den Timerwert von `Timer` abfragt und dann anzeigt.

### Update Text
Fragt den Timerwert des angegebenen Timers ab und schreibt diesen in das angegebene Textfeld.

### Timer
Ein einfacher Timer der über Mirror synchronisiert wird. 

### Sync Timer
Wenn das Objekt vom Server geladen wird, wird jede Sekunde ein Integer `Time` um 1 inkrementiert. Dieser wird über das Netzwerk geteilt.