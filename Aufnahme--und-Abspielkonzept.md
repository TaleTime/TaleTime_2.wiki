TaleTime: Konzept Aufnahme/Abspielen
Es gibt 2 verschiedene Hauptmenüs: eins für Sprecher-Profile (Aufnahme) und eins für Hörer-Profile (Abspielen)

Aufnahme
Hauptmenü (Sprecher)
Die Aufnahme einer neuen Geschichte ist nur bei Sprecher-Profilen möglich. Das Hauptmenü bei einem Sprecher-Profil soll eine Suchleiste haben, mit der der Benutzer seine eigenen aufgenommenen Geschichten nach Titel oder Tags durchsuchen kann.  Des Weiteren gibt es eine Liste LatestStories, bei der dem Benutzer seine letzten 5 aufgenommenen Geschichten in einer Liste angezeigt werden (horizontal angeordnet). Darunter ist eine Liste MyRecordedStories, die dem Benutzer einen Teil aller bereits aufgenommenen Geschichten anzeigt. Neben der Liste gibt es einen „see all“-Button, mit dem man zum AllStories-Fenster weitergeleitet wird: in diesem Fenster sind alle Geschichten des Benutzers in einer vertikalen Liste und einer Suchfunktion.
Bei jeder Geschichte sind mehrere Optionen zur Auswahl:
	Eine Geschichte bearbeiten können (🖊-Icon): Der Benutzer kann den Titel der Geschichte ändern, Tags ändern (alte Tags löschen, neue hinzufügen) und das Bild der Geschichte ändern ( Beim Drücken auf das alte Bild gibt es die Option ein Bild aus der Galerie des Smartphones als neues Bild für die Geschichte auszuwählen). Wenn der Benutzer mit der Bearbeitung der Geschichte fertig ist, dann kann er die Änderungen mit dem „save“-Button speichern. Wenn die Geschichte bereits hochgeladen wurde, dann werden die Änderungen auch direkt in der Datenbank vorgenommen, falls die Geschichte noch nicht hochgeladen wurde werden die Änderungen an der Geschichte nur lokal gespeichert.
	Eine Geschichte löschen können (🗑-Icon): Der Benutzer kann gespeicherte Geschichten löschen. Beim Drücken auf den Button bekommt der Benutzer eine Bestätigung, ob er die Geschichte wirklich löschen möchte, wenn der Nutzer dies bestätigt, dann wird die Geschichte lokal vom Gerät des Benutzers gelöscht und wenn diese hochgeladen wurde, dann auch aus der Datenbank der Geschichten. Wenn die Geschichte nur mit den Hörer-Profilen des gleichen Accounts geteilt wurde, dann wird diese aus der MyStories-Liste der Hörer-Profile entfernt.
	Eine Geschichte hochladen können (Upload-Icon): Der Benutzer wird zu einem Upload-Fenster weitergeleitet, bei dem er auswählen kann, ob die Geschichte für alle Benutzer hochgeladen werden soll oder nur mit den Hörer-Profilen des eigenen Accounts geteilt werden soll. 
Das Hauptmenü eines Sprecher-Profils hat eine Navigationsleiste bei dem die folgenden Punkte stehen:
•	AllStories: Der Benutzer wird zum Fenster mit allen seinen aufgenommenen Geschichten weitergeleitet
•	RecordStory: Der Benutzer wird zum Fenster zum Aufnehmen einer neuen Geschichte weitergeleitet ( CreateStory-Fenster)
Neue Geschichte erstellen (CreateStory)
In diesem Fenster kann der Benutzer:
•	einen Titel für seine neue Geschichte eingeben (Textfeld)
•	ein Bild hochladen (durch Drücken auf den Button für das Bild kann der Nutzer ein Bild aus der Galerie seines Smartphones auswählen; wenn der Benutzer kein Bild auswählt, dann erhält die Geschichte automatisch ein Standard-Bild).
•	Der Geschichte Tags hinzufügen (z.B. Kindergeschichte, lustig, traurig), diese sind jedoch nur optional
•	Mit dem „continue“-Button zur eigentlichen Aufnahme fortfahren. Wenn der Benutzer keinen Titel eingegeben hat bekommt der Benutzer eine Rückmeldung, dass er erst einen Titel eingeben muss, um fortzufahren. Ansonsten wird der Benutzer zum RecordNewStory-Fenster weitergeleitet und es wird eine neue Liste StoryList mit den eingegebenen Informationen erstellt und an die RecordNewStory-Klasse weitergegeben.

Geschichte aufnehmen (RecordNewStory)
Aufbau der Seite:
•	„record“-Button: durch das Drücken des Buttons startet man eine neue Aufnahme. Eine Aufnahme kann maximal 5 Minuten sein und durch Erneutes Drücken des Buttons wird die Aufnahme pausiert/wiedergegeben (Play-Icon wird zu einem Pause-Icon). Wenn die 5 Minuten abgelaufen sind kommt ein Popup, dass die maximale Aufnahmezeit pro Teil erreicht wurde und ob man den Teil speichern möchte. Wenn der Benutzer den Teil speichern möchte kann er dem Teil noch einen Namen geben.
•	„abort“-Button: bricht die aktuelle Aufnahme ab. Der Benutzer erhält eine Bestätigung, ob er das wirklich tun möchte, wenn ja wird die aktuelle Aufnahme beendet
•	„save part“-Button: beim Drücken des Buttons erhält der Benutzer die Bestätigung, ob er die Aufnahme wirklich speichern möchte, wenn er bestätigt kann er einen Namen für den Teil eingeben (wenn der Benutzer keinen angibt bekommt er automatisch den Namen „Part“ + Nr. des aufgenommenen Teils) und danach auf Speichern drücken. Danach wird der Teil zur Liste der Aufnahme (RecordList) hinzugefügt.
•	Eine Liste (mit Scrollbar), in der alle bereits aufgenommenen Teile stehen und bei jedem Teil sind mehrere Funktionen zur Auswahl:
o	Abspielen: Neben jedem aufgenommenen Teil ist ein „play“-Button, mit dem er abgespielt und pausiert (Wechsel zu Pause-Icon) werden kann 
o	Bearbeiten(🖊-Icon): öffnet ein Popup, bei dem der Titel des Teils geändert werden kann



o	Löschen(🗑-Icon): der Benutzer bekommt eine Bestätigung, ob er den ausgewählten Teil wirklich löschen möchte, wenn ja wird der Teil aus der RecordList entfernt. Wenn ein Teil der mitten oder am Anfang der Liste steht gelöscht, dann werden die Positionen der anderen Teile automatisch angepasst
o	Reihenfolge des Teils ändern (Optional): 

•	„continue“-Button: Bestätigung, ob man mit der Aufnahme der Geschichte fertig ist, wenn der Benutzer bestätigt wird er zum Save/Share-Fenster weitergeleitet
Geschichte speichern/hochladen (Save-/Share)
Bei diesem Fenster bekommt der Benutzer die Möglichkeit die Geschichte erstmal nur auf seinem Gerät zu speichern oder diese direkt hochzuladen/teilen. Beim Teilen hat der Nutzer 2 Möglichkeiten: er kann die Geschichte mit allen Usern teilen. Hierbei wird die Geschichte in die Datenbank mit allen Geschichten hochgeladen und kann von allen Hörer-Profilen in der Suche gefunden werden. Bei der anderen Option wird die Geschichte nur mit den Hörer-Profilen des gleichen Accounts geteilt. Bei dieser Option ist die Geschichte unter dem Punkt MyStories im Hauptmenü der Hörerprofile zu finden und diese erhalten eine Nachricht das eine Geschichte geteilt wurde.


Abspielen
Hauptmenü: Hörer
Das Abspielen und Suchen von Geschichten ist hauptsächlich bei Hörer-Profilen möglich (Sprecher können nur eigene Aufnahmen anhören). Die Hauptseite der Hörer verfügt über eine Suchleiste, in der nach Titel, Tags und einem bestimmten Autor gesucht werden kann. Übereinstimmende Ergebnisse werden in Form einer Liste angezeigt. Wenn der Benutzer auf eine Geschichte drückt wird er zum PlayStory-Fenster der ausgewählten Geschichte weitergeleitet.
Das Hauptmenü verfügt weiterhin über die Funktion „Last Heard“, bei der die 5 letzten angehörten Geschichten in Form einer (horizontalen) Liste angezeigt werden.
Bei MyStories werden in einer Liste alle Geschichten angezeigt, die von Sprecher-Profilen des eigenen Accounts geteilt wurden.
Neben jeder angezeigten Geschichte ist ein Herz-Icon als Button, mit dem man Geschichten als Favorit hinzufügen und auch wieder entfernen kann.
Das Hauptmenü eines Hörer-Profils hat eine Navigationsleiste bei dem die folgenden Punkte stehen:
•	Favorites:  Leitet den Benutzer zum Fenster mit allen als Favoriten gespeicherten Geschichten weiter
•	MyStories: Leitet den Benutzer zum Fenster mit allen von Sprecher-Profilen des gleichen Accounts geteilten Geschichten weiter
Geschichte abspielen (PlayStory)
Struktur der Seite: 
•	Bild der Geschichte 
•	Titel der Geschichte, neben dem Titel Herz-Icon zum Hinzufügen/Entfernen zu/aus den Favoriten 
•	Name des Autors (UserID) 
•	Gesamtdauer der Geschichte 
•	Liste in der die einzelnen Teile der Geschichte mit ID und Dauer des Teils stehen. Wenn man einen Teil der Geschichte andrückt öffnet sich im unteren Teil der App ein Abspielfenster, bei dem: 
	der Name des aktuell abgespielten Teils steht,  
	ein Abspiel-/Wiedergabe-Button 
	ein Button, um zum vorherigen Teil zu gehen (wenn der Button beim ersten Teil der Geschichte gedrückt wird, dann wird der Teil von Anfang an wieder abgespielt, ansonsten wird zum vorherigen Teil gesprungen) 
	einer um zum nächsten Teil (next) zu gehen (wenn der Benutzer beim Letzten Teil auf next drücken will ist der Button deaktiviert)  
	ein Lautstärke-Regler,  
	ein Button um 5/10/15 Sekunden vor-/zurückzugehen 
	Abbruch-Button in der rechten Ecke des Abspielfensters (-->abort): Wenn der Benutzer auf abort drückt bekommt er eine Bestätigung, ob er die Wiedergabe wirklich beenden möchte, wenn ja wird das Abspielen der Geschichte beendet und das Abspielfenster geschlossen 
o	Optionale Funktion: Wenn der User zurück zum Hauptmenü geht und das Abspielfenster nicht schließt wird die aktuell ausgewählte Geschichte immer noch im Abspielfenster abgespielt 
