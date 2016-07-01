# Willkommen zu unserer Dokumentation

# Inhaltsverzeichnis
1. Projektidee
    * Exposé
    * Use-Case Diagramm
2. Definierung der Ressourcen
    * Überlegungen
    * Unsere Ressourcen
3. Anwendungslogik
    * Service
    * Dienstnutzers
4. Ziele
5. Irrwege/Denkfehler
6. Arbeitsmatrix


# 1. Projektidee

## Exposé

**Gruppe:** Kodona

**Gruppenmitglieder:** Dennis Dick, Pendolino Vincenzo

**Idee:** Bibliothek Verleihsystem

**Beschreibung:**

Dieses System soll den Studierenden, Dozenten und Professoren dabei helfen schnell das gewünschte  Buch, Hörbuch oder eBook zu finden.

So wird das System Online zur Verfügung gestellt, nach dem Login erhält man die Rechte auf die Datenbanken der Bibliothek zuzugreifen. Der Nutzer sucht in der Datenbank nun nach seinem gewünschten Artikel, sobald er es gefunden hat werden Ihm Daten zum Artikel angezeigt wie ISBN, Titel, Autor, Erscheinungsjahr aber auch ob es grad Verliehen ist oder Verfügbar und in welcher TH-Bibliothek es sich befindet. 

Wenn das (z.B. Buch) nun in der Datenbank gefunden wurde und es sich im Verfügbar Status befindet kann der Nutzer sich das Buch reservieren lassen und es sich in der Bibliothek abholen.

## Use-Case Diagramm

![alt text](https://github.com/kodonad/WBA2_SS16_Kodona/blob/pendolino/Projekt/use-case%20bibliothek.png "Logo Title Text 1")

# 2. Definierung der Ressourcen

## Überlegungen

Wir haben ein Verleihsystem entwickelt das in der TH-Bibliothek genutzt werden soll, um dies zu Realisieren haben wir uns überlegt welche Ressourcen dafür notwendig sind, da haben wir uns für folgende Ressourcen entschieden.

*User, Bücher, Hörbücher, eBooks, Bibliotheken*

## Unsere Ressourcen

+ User
    + Der User steht für den Nutzer des Systems oder auch anders gesagt der Kunde der sich ein Buch aus der Bibliothek ausleihen möchte.
+ Bücher
    + Die Bücher sind die Objekte, die in den jeweiligen Bibliotheken zur Verfügung gestellt werden, und die Objekte die sich ein Nutzer/Kunde ausleihen kann.
+ Hörbücher
    + Die Hörbücher sind die Objekte, die in den jeweiligen Bibliotheken zur Verfügung gestellt werden, und die Objekte die sich ein Nutzer/Kunde ausleihen kann.
+ eBooks
    + Die eBooks sind die Objekte, die in den jeweiligen Bibliotheken zur Verfügung gestellt werden, und die Objekte die sich ein Nutzer/Kunde ausleihen kann.
+ Bibliothek
   + Die Bibliothek ist für die Lagerung der Objekte zuständig.

# 3. Anwendungslogik

## Service

Das System ist durchgehend für die Nutzer Online mit einer immer Aktuellen Datenbank aller Bücher, Hörbücher und eBooks und deren Informationen in allen TH-Bibliotheken.

## Dienstnutzers

Die Nutzung dieses System ist so angelegt, dass sich ein Kunde Online in das Bibliotheken System Anmelden muss wodurch er Zugang zur Datenbank bekommt. Der Nutzer kann nun das gewünschte Buch, Hörbuch oder eBook im System suchen, ist die suche Erfolgreich erscheinen alle Exemplare mit Informationen wie ISBN, Autor, Erscheinungsjahr, deren Status (Verliehen oder Verfügbar) und in welcher Bibliothek das Buch, Hörbuch, eBook befindet.

Nun kann der Nutzer sich das Buch Reservieren lassen und in der Bibliothek abholen.

# 4. Ziele

Unser Ziel ist es, dass ein Eintrag entsteht, wenn ein Nutzer sich ein Buch,Hörbuch oder eBook "ausleiht" und das auch ausgegeben werden kann.

Bei Fehlerhaften Eingaben und Ausgaben soll das System mit verständlichen Fehlermeldungen reagieren.

# 5. Irrwege/Denkfehler

Zusammenfassung folgt.....

# 6. Arbeitsmatrix

| Aufgaben | Dennis | Vincenzo |
| ------------- |:-------------:| -----:|
| Dokumentation      |  |  |
| Client-Programmierung |  |  |
| Server-Programmierung |  |  |
| View-Programmierung |  |  |
