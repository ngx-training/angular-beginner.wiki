# Übung zum Angular Routing

In unserer Anwendung wollen wir zwei Verwaltungsbereiche (News, User) haben. Jeder der Bereiche soll über eigenen URL-Pfad erreichbar sein (z.B.: /news).

Auf jeder Seite soll eine Liste von verfügbaren News oder Users dargestellt werden. Beim Klicken auf ein Listenelement soll die Detailseite des jeweiligen Elementes aufgehen. Die Detailseite soll eine Kind-Route der Listen-Seite sein.

Mögliche Strukter:

- /news
  - /news/{id}

## Ziel der Aufgabe

Das Verfestigen des Wissens zu:

- Komponenten erstellen
- Services erstellen
- Routen erstellen
- HTTP-Calls


## Hinweise:

Denkt bitte an den `<router-outlet>`-Tag und an die `children: Routes[]`-Eigenschaft der `Route`-Eigenschaft.