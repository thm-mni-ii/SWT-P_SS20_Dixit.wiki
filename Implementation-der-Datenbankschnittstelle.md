Zum Speichern unserer Fragen nutzen wir Cloud Firestore. Daten werden in folgender Struktur gespeichert: 

* swt-p-ss20-profcollector
  * QuestionSets
    * Docent: String
    * Module: String
    * Name: String
    * Questions[]: DocumentReference
  * Questions
    * Answer: String
    * Difficulty: int
    * Question: String

Es können also Fragen und Fragensammlungen angelegt werden.