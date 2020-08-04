Zum Speichern unserer Fragen nutzen wir Cloud Firestore. Daten werden in folgender Struktur gespeichert: 

* swt-p-ss20-profcollector
  * QuestionSets
    * Docent: String
    * Module: String
    * Name: String
    * Questions: DocumentReference[]
  * Questions
    * Answer: String
    * Difficulty: int
    * Explanation: String
    * QuestionText: String

Es können also Fragen und Fragensammlungen angelegt werden.

# Benutzung in Unity
Um Daten von der Datenbank anfragen zu können muss für das Projekt eine Standartinstanz also eine Referenz auf die genutzte Datenbank gesetzt werden.
```csharp
private Lazy<FirebaseFirestore> _db = new Lazy<FirebaseFirestore>(() =>
    {
        // Set up the Editor before calling into the database.
        FirebaseApp.DefaultInstance.SetEditorDatabaseUrl("https://swt-p-ss20-profcollector.firebaseio.com/");

        // Get the root reference location of the database.
        return FirebaseFirestore.DefaultInstance;
    });
    public FirebaseFirestore db => _db.Value;
```
Spielintern werden Fragen und Fragensammlungen durch die Klassen `Question` und `QuestionSet` repräsentiert.
Fragen und Fragensammlungen werden wie folgt aus der Datenbank geholt:

Fragen:
```csharp
return await reference.GetSnapshotAsync().ContinueWith<Question>((task) =>
        {
            if (task.IsFaulted) throw task.Exception;

            var snapshot = task.Result;
            if (!snapshot.Exists)
            {
                Debug.Log(string.Format("Question document {0} does not exist!", snapshot.Id));
                return null;
            }
            return snapshot.ConvertTo<Question>();
        });
```
Fragensammlungen:
```csharp
return await docRef.GetSnapshotAsync().ContinueWith<QuestionSet>((task) =>
        {
            if (task.IsFaulted) throw task.Exception;

            var snapshot = task.Result;
            if (!snapshot.Exists)
            {
                Debug.Log(string.Format("QuestionSet document {0} does not exist!", snapshot.Id));
                return null;
            }
            return snapshot.ConvertTo<QuestionSet>();
        });
```