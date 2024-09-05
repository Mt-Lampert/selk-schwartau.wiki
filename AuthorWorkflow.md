
## Der Workflow

Der Workflow beschreibt, wie man normalerweise, d.h. in welchen Schritten man
„für gewöhnlich“ oder „am besten“ seine Arbeit erledigt. Ein solcher Workflow,
genau eingeteilt in Schritte und Abfolgen, empfiehlt sich auch für _Hugo_ und _Git_
innerhalb von _VS Code._ 

Jeder Workflow erfordert eine gewisse Einarbeitung, ist am Ende aber sehr
logisch und immer zuverlässig.

## Eine typische Arbeitssitzung

Das folgende Beispiel soll verständlich machen, wie die Arbeit mit diesen drei
Werkzeugen im Normalfall abläuft.

### Der Plan

Wir wollen die Startseite unserer Website auf den neuesten Stand bringen. Zwei
alte Einträge sollen verschwinden, ein neuer Eintrag vorgenommen werden. Die
Arbeit soll mit _Git_ gesichert und auf den Webserver der
Martin-Luther-Gemeinde hochgeladen werden.

#### Schritt 1: Lokalen Webserver starten

Hugo bringt einen eigenen kleinen Webserver mit, mit der wir unsere Änderungen
„in Echtzeit“ im Browser verfolgen können. Dafür muss er im VSC-Terminal
gestartet werden. Aufrufen können wir das Terminal oben im Menü mit 
`View > Terminal`. Dort müssen wir dann folgenden Befehl ausführen:

```bash
make dev
```

Damit wird der lokale Webserver gestartet.

Wenn wir jetzt im Browser `http://localhost:1313` aufrufen. Dort können wir die
Startseite sehen.

#### Schritt 2: Die Datei bearbeiten

Wir öffnen die Datei `content/_index.md`. Dort führen wir die Änderungen durch,
indem wir, wie geplant, zwei 
<span style="color:darkorange">Shortcode-Blocks</span> löschen und einen neuen 
<span style="color:darkorange">Shortcode-Block</span> hinzufügen.

Wir überprüfen das Ergebnis im Browser. Der lokale Hugo-Webserver lässt alle
unsere Änderungen sofort im Browser sichtbar werden. 

Nachdem wir ein paar letzte Korrekturen vorgenommen haben, kommen wir an den
Punkt, wo wir sagen: „So soll es sein, so kann es bleiben, so hab ich es mir
gewünscht!”, und wir speichern unsere Änderungen ein letztes Mal ab.

#### Schritt 3: Unsere Änderungen in Git registrieren (‚committen‘)

> [!note]
> Ausführlich mit Erklärungen: [[hier|GitForAuthors]]

Jetzt geht es darum, unsere Arbeit zu sichern und für alle Team-Mitglieder
zugänglich zu machen. Sichern müssen wir sie gegen unbeabsichtigtes Löschen, 
oder unbeabsichtigtes Überschreiben, entweder durch uns selbst oder durch
übereifrige Team-Mitglieder, die von unserer Arbeit keine Ahnung haben. Das ist
die Aufgabe, die Git übernimmt.

Wir tun das, indem wir ganz links in VS Code auf den Git-Button klicken und im
Git-Seitenfenster das `+` neben `Changes` klicken. Damit werden alle geänderten
Dateien für den Commit markiert. Ja, es können auch mehrere Dateien sein, wenn
wir z.B. noch Bilder hinzufügen mussten, die zu unserer Änderung gehören.
Git-Vertraute sprechen hier vom „Staging“. Damit ist das Reservieren für den
nächsten Commit gemeint.

Wenn alle Dateien markiert sind, die zu unserem Arbeitsgang gehören, können wir
den Commit vornehmen. Dafür fügen wir in das Textfeld über dem `Commit`-Button
eine kurze Mitteilung ein, die den __Zweck__ unser Änderungen beschreibt. In
unserem Beispiel könnte diese Mitteilung `pp: Update 10/2024` lauten. Das `pp:`
steht für _purpose_ und erläutert den Rest der Mitteilung: Die Änderung hatte also
den Zweck (purpose), die Seite für Oktober 2024 auf den neuesten Stand zu bringen.
Andere gängige Einleitungen sind `new:` (etwas Neues wurde hinzugefügt) oder `ref:`
(Refactoring/Umbau), wenn die Struktur des Projekts geändert werden musste.

_Welche_ Änderungen vorgenommen wurden, brauchen wir in der Mitteilung nicht
angeben – sie lassen sich direkt nebenan im Anzeigefenster ablesen.

Jetzt sind unsere Änderungen gesichert und kann auf GitHub hochgeladen werden.
Damit steht sie auch allen anderen Team-Mitgliedern zur Verfügung und können in
ihre lokale Projekt-Version eingepflegt werden.

#### Schritt 4: Unseren Commit auf GitHub hochladen (Push and Pull)

Wenn unser Commit abgeschlossen ist, brauchen wir dafür nur noch auf den neuen
Button `Sync Changes` klicken. Alternativ könnte wir auch `push` im
Source-Control-Menü auswählen. Wenn alles gut geht, haben wir mit unserer
Arbeit keine _Konflikte_ erzeugt. Damit ist unsere Arbeit mit Git an dieser
Stelle abgeschlossen. Die neue Version der Startseite, die wir erarbeitet
haben, liegt nun auf GitHub und ist nun auch hochoffiziell der „neueste Stand“
für alle Team-Mitglieder.

Noch ein paar Details: Beim Klick auf `Sync Changes` werden automatisch alle
Updates heruntergeladen („pull“), die seit unserem letzten Commit (also dem vor
dem aktuellen Arbeitsgang) nach GitHub hochgeladen wurden. In der Regel „beißt“
sich das nicht mit unserer Arbeit, weil nur selten verschiedene Team-Mitglieder
dieselben Zeilen in denselben Dateien ändern. Sollte dieser Fall aber doch
einmal eintreten, spricht man von einem _Konflikt._ Dann weigert sich _Git,_
unseren Commit nach GitHub hochzuladen, und zwar so lange, bis wir jeden
einzelnen Konfliktfall ausgeräumt haben. Mehr dazu im [Git-Artikel]() dieses
Wikis.

#### Die Änderungen auf den MLG-Webserver hochladen

Dafür müssen wir als erstes den lokalen Hugo-Web-Server beenden. Das geschieht
mit `Strg-C` im Terminal. Wir landen wieder in einem Prompt, d.h. das Terminal
wartet wieder auf eine Eingabe von uns.

An dieser Stelle führen wir folgenden Befehl aus:

```bash
$ make publish
```

Damit wird alles im `/public`-Ordner vollständig gelöscht und die Webseite
(HTML, CSS, Javascript) vollständig neu aufgebaut.

Jetzt müssen wir nur noch _FileZilla_ öffnen und den Inhalt von `/public` per
FTP auf den Server der Martin-Luther-Gemeinde übertragen.

