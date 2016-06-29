# Spezifikation der Dienste

Um die Dienste spezifizieren zu können haben wir uns als aller erstes überlegt, welche Ressourcen wir benötigen um unsere Anwendung umsetzen zu können.    
Als Ressource haben wir zum einen die Fahrt und auch den Benutzer genauer betrachtet. 
Bei beiden Ressourcen ist es möglich mit der `GET`Methode eine Liste aller Fahrten und Benutzer ausgegeben zu bekommen.   
Gibt man zu einer der Ressourcen auch noch eine `ID` an, so kann man Informationen zu einer BESTIMMTEN Fahrt oder zu einem BESTIMMTEN Benutzer erhalten.    
Mit der Methode `DELETE `ist es möglich Fahrten oder Benutzer zu löschen.    
Die Methode `POST `ist dazu da, um eine neue Fahrt oder einen neuen Benutzer zu erstellen.    
Mit der Methode `PUT `kann man eine bestehende Fahrt oder einen bestehenden Benutzer aktualisieren.    
Zum Schluss haben wir uns zu der jeweiligen Ressource mit ihren Methoden den Contenttype festgelegt.         


| Ressource     | Methode | Semantik                                                    | Contenttype(req) | Contenttype(res) |
|---------------|---------|-------------------------------------------------------------|------------------|------------------|
| /fahrten        | GET     | Gibt eine Liste aller eingetragenen Fahrten der DB aus.     | text/plain      | application/json |
| /fahrten{id}    | GET     | Gibt Informationen zu einer bestimmten Fahrt aus.           | text/plain      | application/json |
|               | DELETE  | Löscht eine bestehende Fahrt.                               |  text/plain       |                  |
|               | POST    | Erstellt eine neue Fahrt.                                   | application/json                 | application/json                 |
|               | PUT     | Aktualisiert Informationen einer bereits vorhandenen Fahrt. | application/json |  application/json |
| /users| GET     | Gibt alle Benutzer in einer Liste aus.                      |  text/plain           | application/json |
| /users{id} | GET     | Gibt Informationen eines bestimmten Nutzers aus.            | text/plain       | application/json |
|               | DELETE  | Löscht einen bestehenden Nutzer.                            | text/plain    |                  |
|               | POST    | Erstellt einen neuen Nutzer.                                | application/json | application/json |
|               | PUT     | Aktualisiert Daten eines bestehenden Nutzers.               | application/json | application/json |