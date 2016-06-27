Im folgenden wird auf für uns relevantenC HTTP-Statuscodes eingegangen. Dabei haben wir uns überlegt, welche in unserem Projekt von besonderer Wichtigkeit sein könnten.      



| Code | Nachricht             | Bedeutung                                                                                                                                                                               |
|------|-----------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 200  | OK                    | Erfolgreiche Bearbeitung der Anfrage, Antwort mit dem Ergebnis der Anfrage wird übertragen.                                                                                             |
| 201  | Created               | Erfolgreiche Bearbeitung der Anfrage, die angeforderte Ressource wurde vor dem Senden der Antwort erstellt, möglicherweise enthält „Location-“ Header-Feld die Adresse dieser Ressource |
| 400  | Bad Request           | Die Anfrage Nachricht war fehlerhaft aufgebaut.                                                                                                                                         |
| 404  | Not Found             | Eine Ressource kann nicht gefunden werden. Kann auch verwendet werden um Anfragen abzuweisen.                                                                                           |
| 405  | Method Not Allowed    | Die Anfrage muss mit anderen Methoden gestellt werden (z.B.:,GET ). Erlaubte Methoden für eine Ressource werden im „Allow“-,Header-Feld der Antwort übermittelt.                        |
| 406  | Not Acceptable        | Die Ressource, welche gefordert wird steht nicht in der gewünschten Form zur Verfügung. Valide „Content-Types“ können in der Antwort übermittelt werden.                                |
| 500  | Internal Server Error | Statuscode für unerwartete Serverfehler.                                                                                                                                                |