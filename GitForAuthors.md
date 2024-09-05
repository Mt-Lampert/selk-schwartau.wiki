# Arbeiten mit Git und Github

Warum ist es wichtig, mit Git zu arbeiten? Antwort: Weil die Arbeit ohne Git
ein paar sehr unangenehme Überraschungen bereithält. Ein Beispiel mag das
erläutern.

### Fallbeispiel: Wie Git unsere Arbeit sichert

Während meiner Ausbildung hatte unser Kurs das Thema „Webseitenprojekt“. Wir
hatten zwei Wochen Zeit, um in Einzelgruppen eine fiktive Webseite für
verschiedene Hotels in Hamburg zu erstellen: Eine Startseite und mindestens
zehn Unterseiten sollten am Ende jedes Projekts gestaltet, auf Hochglanz
poliert und fertig für den freien Markt sein. (Ich erinnere mich noch: Der
Antrag eines Teilnehmers, die Webseite für ein ... sagen wir: in Insiderkreisen
berühmtes Hotel in St. Pauli zu gestalten, wurde vom Kursleiter nach kurzer
Bedenkzeit abgelehnt. Aber ich schweife ab.)

Niemand bei uns kannte Git, als wir in dieses Projekt hineingingen, und das
sollte sich in einem Fall beinahe sehr bitter rächen. Was war
passiert? Ein Team-Mitglied, Cornelia, hatte die Arbeit für eine der
Nebenseiten übernommen und einen ganzen Vormittag investiert, um die letzten
Korrekturen und Verschönerungen einzupflegen. Sie war sehr zufrieden mit ihrer
Arbeit und lud ihr Werk erleichtert und stolz auf den Webserver hoch, den der
Kursleiter für ihre Gruppe eingerichtet hatte.

Dann kam der Nachmittag, und ein anderes Team-Mitglied, Peter, änderte die
Logo-Datei genau auf der Seite, die Cornelia am Vormittag bearbeitet hatte.
Ein kleiner Eingriff, nicht der Rede wert, und auch er lud das Ergebnis seiner
Arbeit auf den Webserver hoch.

Und das hatte Folgen: Die komplette Arbeit von Cornelia war mit dieser kleinen
Änderung einfach „übergebügelt“ worden, denn Peter hatte auf seinem Rechner
nicht mit der neuesten Version von Cornelia gearbeitet, sondern mit einer
älteren Version vor Cornelia. Die Arbeit von Cornelia war glücklicherweise
nicht verloren, denn sie hatte immer noch ihre Arbeitskopie auf ihrem Rechner,
aber der Fehler wurde erst entdeckt, als kurz vor der Abgabe noch einmal alles
überprüft wurde, da, wo der Stress am größten war.

Mit Git wäre das nicht passiert.

Hätte Cornelia ihre Arbeit mit Hilfe eines Commits in Git registriert und hätte
sie ihren Commit auf einen Git-Server wie GitHub oder GitLab hochgeladen
(„gepusht“), wäre alles sicher gewesen und der Fehler sofort angezeigt worden.
Peters Version wäre beim Hochladen automatisch auf den neuesten Stand gebracht
und in seine eigene Arbeit integriert worden, bevor _seine_ Änderungen
den Git-Server erreicht hätten. Nichts von Cornelias Arbeit wäre gelöscht worden, 
und wenn sie beide dieselben Zeilen bearbeitet hätten, hätte Git mit einem 
Konflikt-Alarm reagiert und ihnen die Gelegenheit gegeben, sich zusammen zu setzen
und eine gemeinsame Lösung für die Konflikte auszuarbeiten.

Das ist der Segen von Git. Es sichert die Arbeit aller am Projekt Beteiligten
ab, indem es jede vorgenommene Änderung beim Commit in einer eigenen Version
abspeichert und diese Version auf Wunsch jederzeit wieder zugänglich macht. Git
hat noch viele andere tolle Features zu bieten, aber dieses hier ist das
wichtigste. Es rettet unsere Arbeit davor, unwiderbringlich verloren zu gehen.

### Die Arbeit mit Git für Autoren

Wir haben es bereits im _Workflow_-Artikel angesprochen: Die Arbeit mit _Git_
geht in _Visual Studio Code_ wie folgt vor sich:

1. In _Visual Studio Code_ einstellen, das Neueste von GitHub automatisch
   regelmäßig herunterzuladen. (Mit freundlichen Grüßen an Peter.)
0. Unsere Arbeit / unsere Änderungen durchführen. Auch eine neue Seite oder
   eine andere neue Datei wie z.B. ein neues Bild gilt als Änderung.
0. Weiterarbeiten, bis wir an den Punkt kommen, wo wir sagen: „So soll es sein,
   so kann es bleiben. So hab ich es mir gewünscht!“ Das ist der perfekte
   Moment, um unsere Arbeit bei Git zu registrieren, im Insider-Jargon: zu
   committen. In VS Code geschieht das so:
    
    1. Wir klicken den Git-Button ganz links in VS Code.
    0. Bei den `Changes` klicken wir auf das `+` bei jeder Datei, die wir für
       unseren Commit vorgesehen haben. Das können mehrere Dateien sein, z.B.
       können da auch Bild-Dateien dabei sein, die wir dem Projekt neu
       hinzugefügt haben. Sie gehören _auch_ zu unseren aktuellen Änderungen.
       Durch das Klicken auf `+` werden die Dateien für den Commit „gestaged“
       (Git-Jargon).
    0. Wir fügen in das Textfeld über dem `Commit`-Button eine kurze Mitteilung
       ein, die den __Zweck__ unser Änderungen beschreibt. Diese Mitteilung
       leiten wir mit `pp:` ein, wenn wir den Zweck unserer Änderung erklären
       wollen (_purpose_) oder mit `new:`, wenn wir etwas Neues ins Projekt
       eingefügt haben, oder mit `ref:`, wenn wir das Projekt oder Teile davon
       umgebaut / neu organisiert haben (Fachjargon: _Refactoring_).
    0. Wir klicken den `Commit`-Button.

Damit ist unsere Arbeit in Git registriert und gesichert 

> [!tip]
> Es lohnt sich, kleinteilig zu committen, d.h. große Vorhaben in kleinere
> Einheiten zu zerlegen und dann jede kleine Einheit bei Git zu registrieren –
> statt einen „Riesenbatzen“ mit 10 oder mehr Dateien und Dutzenden von
> Änderungen in einem einzigen Commit zu versammeln.

4. Bevor wir unsere Arbeit auf den Webserver der Martin-Luther-Gemeinde
   hochladen, sollten wir sie bei _GitHub_ hochladen. Das geht in _Visual
   Studio Code_ sehr einfach: Wir klicken auf `Sync Changes`. In der Regel ist
   das alles, was wir zu tun haben. In so gut wie allen Fällen wird es bei
   unserem Webprojekt kaum zu _Konflikten_ kommen, weil im Moment jeder
   „seine eigenen“ Dateien bearbeitet, für die er zuständig ist.



