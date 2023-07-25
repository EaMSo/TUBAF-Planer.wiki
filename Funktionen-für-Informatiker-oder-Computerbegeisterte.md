# Datenbank Zugriff
Nach dem ersten Starten des TUBAF-Planers wird die Datenbank auf dem Computer des Users angelegt. Der Pfad kann durch einen Klick auf den Button "Datenbankpfad kopieren" herausgefunden werden. Erfahrene Benutzer können so Zugriff auf die SQLite Datei bekommen und dort selbständig Module in der Datenbank selbst bearbeiten. Unerfahrenen Nutzern wird davon jedoch abgeraten. Um die Datenbank zu bearbeiten können Tool wie der [DBBrowser für SQLite](https://sqlitebrowser.org/) verwendet werden. 

Auch kann die Datenbank bei bedarf durch eine neuere ausgetauscht werden hier gibt es aber einige Dinge zu beachten:
- die Datei muss TUFreibergModule.db heißen
- die Felder und der Tabel Name muss exakt dem Orginal Table entsprechen
- für Art gibt es nur Vorlesung, Übung, Praktikum, Seminar, Kolloquium, Blockkurs
- Turnus ist nur gerade Woche, ungerade Woche und wöchentlich (null wird als Wöchentlich erkannt)
- Zeiten müssen im Format h:mm angegeben werden
- Wochentage müssen groß und mit richtiger Rechtschreibung geschrieben werden

Um eine Datenbank aus einem bestehenden .csv File zu generieren kann auch das [DBBrowser für SQLite](https://sqlitebrowser.org/) Tool verwendet werden die genaue vorgehensweise: [Youtube-Video](https://www.youtube.com/watch?v=TOqI-KiTBKU&ab_channel=Anujshah)

*Das Programm soll auch selber die Funktion bekommen db Dateien aus .csv Dateien herzustellen diese Funktion wurde jedoch noch nicht realisiert.*