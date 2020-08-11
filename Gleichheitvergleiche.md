Welche Antworten sind gleich? In dieser kurzen Zusammenfassung geht es darum Möglichkeiten zu finden, das Prüfen auf der Abgabe einer richtigen Antwort zu optimieren und somit z.b Rechtschreibfehler zu erkennen.

## Zahlen in Ziffern oder Worten

Um die Gleichheit von Zahlen in Ziffern und Wort zu erkennen, kann man die Ziffern zunächst einfach in Wert umwandeln und das "Stellenwertwort" hinzufügen bzw bei zweistelligen zahlen Einer und Zehner vertauschen:

234 -> zwei-hundert-vier-und-dreißig

Randfälle sind hierbei: 11 ("elf" vs "einszehn"), 12 ("zwölf" vs "zweizehn"), 13-19 (da kein "und" dazwischen ist "dreizehn" vs "dreiundzwanzig").

## Rechtschreibung testen

Um Rechtschreibung zu testen, kann man die ["Levenshtein"-Distanz](https://en.wikipedia.org/wiki/Levenshtein_distance) berechnen, um die Ähnlichkeit zwischen Worten festzustellen.

Hierbei wird die "Bearbeitungsdistanz" als Zahlenwert berechnet:

Beispielsweise beim Wort: Baumstumpf und baumstumf kann die Bearbeitungsdistanz mit mit 2 angegeben werden: 
* man fügt das p hinzu
* man schreibt das b groß

So kann eine Abweichung mit einer sehr kleine Levenshtein-Distanz als gleich angesehen werden.

Natürlich bleibt das Risiko hierbei bestehen, dass die Worte doch inhaltlich anders gemeint waren, deshalb muss hier ein Praxistest erfolgen.
