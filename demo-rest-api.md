# Demo REST API

Für die Arbeot mit HTTP-Module von Angular brauchen wir eine REST API. Dafür können mit `json-server` lokal ganz einfach eine Demo REST API starten.

## Einrichtung

### Schritt 1: JSON-Server installieren

`json-server` global auf dem Computer installieren:

```
npm install -g json-server
```


### Schritt 2: db.json erstellen

Für die REST API brauchen wir eine Datenbank, was eine JSON-Datei ist. Diese JSON ist einfach ein großes JSON mit unterschiedlichen Properties.

Diese [db.json](https://github.com/ngx-training/angular-beginner/blob/master/db.json)-Datei herunterladen und global in dem Projekt-Verzeichnis als `db.json` abspeichern.

### Schritt 3: JSON-Server starten

Nach dem wir eine `db.json`-Datei erstellt haben, können wir nun einen lokalen Server mit einer REST API starten.

Zum Starten der REST API dieses Kommando verwenden:

```
json-server --watch db.json
```

### Schritt 4: JSON-Server testen

Nach dem Starten des JSON-Servers, haben wir zwei API-Endpunkte:

- `http://localhost:3000/posts` --> Liste mit Blog-Beiträgen
- `http://localhost:3000/users` --> Liste von Nutzern

Zum Testen können diese Endpunkte einfach im Browser ausgeführt werden. Jetzt können wir alle gängigeg HTTP-Calls mit dieser API ausprobieren.

Beispiele:

- `GET http://localhost:3000/posts` --> Liste von Blog-Beiträgen
- `GET http://localhost:3000/posts/{id}` --> Einzelner Blog-Beitrag

Das gleiche gilt auch für `users`-Endpunkt