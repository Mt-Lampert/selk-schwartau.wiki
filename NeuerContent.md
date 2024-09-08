# Wie man einen neuen Artikel schreibt.

Einfach drauflosschreiben ist der falsche Weg, und er wird für eine Menge Ärger
und Frust sorgen, sobald Hugo seine Arbeit aufnimmt.

### Der Plan

Wir wollen einen neuen Artikel in die Webseite mit aufnehmen mit dem Titel
„Konfirmandenfreizeit in Eisenach“. Da wird es Texte geben und Bilder. (Wir
halten es einfach für die Einsteiger hier.) Einige Bilder werden die volle
Breite der Anzeigefläche haben, andere werden links oder rechts neben einem
Absatz stehen.

### Schritt 1: Das neue Dokument anlegen

In Hugo werden neue Dokumente angelegt, indem man sie von Hugo anlegen lässt.
Das Dokument, das wir anlegen wollen, soll `kf-eisenach.md` heißen und in der
Rubrik `aktuell` stehen. Dazu rufen wir in _Visual Studio Code_ das Terminal
auf (`View > Terminal`) und geben folgendes ein:

```bash
$ hugo new content/aktuell/kf-eisenach.md
```

Mit diesem Befehl werden folgende Dinge ausgeführt und in die Wege geleitet:

1. Da im Verzeichnis `archetypes/` die Datei `aktuell.md` existiert, wird sie
   nach `content/aktuell/kf-eisenach.md` kopiert und eine überarbeitete Version
   des Dateinamens als Titel im _Front Matter_ eingetragen.
   Falls `aktuell.md` nicht existiert hätte, hätte Hugo die Datei
   `archetypes/default.md` kopiert.
0. Die neue Unterseite kann im Browser unter
   `http://localhost:1313/aktuell/kf-eisenach` angezeigt werden. Erklärungen
   dazu unter [[ContentOrganization]], mit vielen wichtigen 
   Hintergrund-Informationen.
0. Leider wird durch diesen Befehl _kein_ automatischer Eintrag dieser neuen
   Datei im Menü vorgenommen. Das muss ich (MtLam) von Hand nachreichen, sobald
   das Autory (Ich gendere nach
   [Phettberg](https://www.deutschlandfunkkultur.de/entgendern-nach-hermes-phettberg-bis-das-arzty-kommt-100.html))
   mich darum bittet.

### Schritt 2: Den Hugo-Webserver starten

Im gleichen Terminal wie eben geben wir jetzt diesen Befehl ein:

```bash
$ make dev
```

Wer [[AuthorWorkflow]] kennt, für den oder die ist das nichts neues.
Damit wird der interne Hugo-Webserver gestartet, und die Seite kann unter
`localhost:1313/aktuell/kf-eisenach` in Augenschein genommen werden.

### Die neue Datei aufrufen

Jetzt kann die Datei in _Visual Studio Code_ geöffnet werden. Sie empfängt uns mit folgender Ansicht:

[[https://github.com/Mt-Lampert/selk-schwartau/blob/main/static/images/kf-eisenach__code_01.png|alt=kf-eisenach__code]]

Der obere Teil, der zwei Mal mit `---` eingrahmt wird, wird __Front Matter__
genannt. In ihm stehen wichtige Informationen, die Hugo für die Verarbeitung
dieser Datei benötigt: 

1. _title:_ Die Überschrift für den kompletten Artikel. Wenn wir sie ändern,
  ändert sich auch der Titel im Browser. Vollautomatisch!

0. _date:_ Gibt an, wann diese Datei entstanden ist; bitte _NICHT_ ändern; Hugo
   gerät sonst beim Sortieren der Seiten auf der Übersichtsseite (die mit dem
   `_index.md`) in einen Zustand hochgradiger Verwirrung, wenn das Datum nicht
   genau seinen Vorgaben entspricht.

0. _BigPic:_ Der Name der Bild-Datei, die als „großes Bild ganz oben“ auf der
   Seite zu sehen sein soll.

0. _draft:_ Ist das hier nur ein Entwurf? Von der Antwort hängt ab, ob Hugo
   diese Seite beim nächsten `make publish` (siehe [[AuthorWorkflow]])
   berücksichtigt oder ignoriert. Bei `true` wird sie ignoriert, bei `false`
   wird sie berücksichtigt. Wir sollten darauf achten, dass wir nur Seiten
   veröffentlichen, bei denen wirklich alles auf Hochglanz gebracht ist.

0. _prev:_ gibt an, welche Seite unten mit dem Pfeil nach links angesteuert werden soll.

0. _next:_ gibt an, welche Seite unten mit dem Pfeil nach rechts angesteuert werden soll.

Aus Gründen, die mit den Regeln von Webadressen zusammenhängen, __müssen__ die
Angaben für `prev` und `next` wie angegeben aussehen:

```yaml
prev: "../seite-zurueck"
next: "../seite-vorwaerts"
```

Das heißt also:

- mit `../` am Anfang
- ohne Dateiendung

## Den Artikel verfassen.

Artikel werden in Hugo im Markdown-Format verfasst, und zwar so, wie es für
[Commonmark](https://commonmark.org/) definiert wurde. Auf der Seite gibt es
hinter dem Blauen Button eine sehr gute Übersicht über das Markdown-Format und
seine wichtigsten Auszeichnungen. Auch dieses Wiki wurde in _Markdown_
geschrieben und benutzt nur Auszeichnungen, die auf [dieser
Liste](https://commonmark.org/help/) stehen.

## Arbeit mit Bildern 

Zum gegenwärtigen Zeitpunkt gibt es vier Möglichkeiten, Bilder in einen Artikel einzubinden:

1. als Themenbild direkt unter dem Titel
0. als großes Bild mit voller Seitenbreite zwischen zwei Absätzen
0. ein kleineres Bild links neben einem Absatz platziert
0. ein kleineres Bild rechts neben einem Absatz platziert

Um ein großes Themenbild einzubinden, verwendet man im _Front Matter_ den
Eintrag „BigPic:“. Akzeptiert werden nur Bilder, die im `images`-Ordner der
aktuellen Rubrik abgelegt sind.

Um ein großes Bild zwischen zwei Absätzen zu platzieren, verwendet man den
[[Shortcode wide-pic|Shortcodes#wide-pic]].

Um ein kleineres Bild links neben einem Absatz zu platzieren, verwendet man den
[[Shortcode img-left|Shortcodes#img-left-und-img-right]]

Um ein kleineres Bild rechts neben einem Absatz zu platzieren, verwendet man
den [[Shortcode img-right|Shortcodes#img-left-und-img-right]]


### Bildpfade

Bilder sollten nach Möglichkeit immer im `image`-Verzeichnis des Rubrikordners
abgelegt werden, in dem wir gerade arbeiten. Nehmen wir an, für unseren Artikel
über die Konfirmandenfreizeit hätten wir ein großes Bild
`gruppe-auf-der-wartburg.png`, das wir als zentrales Themenbild für diesen
Artikel verwenden möchten.

Wir haben dieses Bild im Ordner `aktuell/images` abgelegt.

Da es als Themenbild für unseren Artikel sein soll, genügt es, im _Front Matter_ 
folgenden Eintrag vorzunehmen:

```yaml
---
# ...
BigPic: "gruppe-auf-der-wartburg.png"
# ...
---
```

Wenn wir die Datei jetzt abspeichern und im Browser überprüfen, sollte das Bild
jetzt direkt unter dem Titel zu sehen sein.

### Bilder aus dem allgemeinen Images-Ordner

Es gibt einige Bilder, auf die _alle_ Seiten Zugriff haben sollten, nicht nur
die Seiten in einer bestimmten Rubrik. Da wäre z.B. das offizielle Logo der
Martin-Luther-Gemeinde. Das kann man überall gebrauchen. Oder Bilder, die im
Kopfteil oder im Fußteil jeder Seite auftauchen – die müssen ebenfalls von
überall her erreichbar sein.

Diese Bilder sind alle, ausgehend vom Projektverzeichnis, im Ordner
`static/images` abgelegt. Wenn wir sie in einem neuen Artikel verwenden wollen,
brauchen wir zwei Dinge:

1. Einen _Shortcode,_ der das Bild in unserem Artikel platziert
2. Eine Pfadangabe im _Shortcode,_ die Hugo ins richtige Bildverzeichnis schickt.

Für die richtige Pfadangabe genügt, dass wir sie mit `/images` beginnen lassen.
Das Slash-Zeichen `/` schickt Hugo an die richtige Adresse.

Beispiel: Um das Logo der Martin-Luther-Gemeinde rechts neben einen Absatz zu
platzieren, würden wir im Markdown den _Shortcode_ `img-right` mit folgenden
Angaben einsetzen: 

```markdown
<!-- Text darüber -->

{{% img-right 
   image="/images/MLG-Logo-_250.png" 
   alt="Logo der MLG" 
%}}
Das hier ist der Absatz. Lorem ipsum dolor sit amet, officia excepteur ex
fugiat reprehenderit enim labore culpa sint ad nisi Lorem pariatur mollit ex
esse exercitation amet. Nisi anim cupidatat excepteur officia. Reprehenderit
nostrud nostrud ipsum Lorem est aliquip amet voluptate voluptate dolor minim
nulla est proident. Nostrud officia pariatur ut officia. 
{{% /img-right %}}

<!-- Text darunter -->
```

Wie man sieht, wird mit `image=""` der Bildpfad festgelegt. `alt=""` gibt den
Text an, den der Browser ersatzweise anzeigen soll, falls er das Bild nicht
finden kann.

### Bilder aus der eigenen Rubrik verwenden.

Hier brauchen wir dieselben zwei Dinge wie oben:

1. Einen _Shortcode,_ der das Bild in unserem Artikel platziert
2. Eine Pfadangabe im _Shortcode,_ die Hugo ins Bildverzeichnis der aktuellen
   Rubrik schickt.

Für die richtige Pfadangabe genügt, dass wir sie mit `../images` beginnen lassen.
Die beiden Punkte und das Slash-Zeichen `/` schicken Hugo an die richtige Adresse.

Alles andere läuft genau so wie oben beschrieben.

