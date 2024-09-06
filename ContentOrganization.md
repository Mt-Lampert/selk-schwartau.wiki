## Wie Inhalte in Hugo organisiert sind.

1. In Hugo befinden sich alle Inhalte im `content/`-Verzeichnis. Die Arbeit
   aller Autoren findet in der Regel nur in diesem Verzeichnis statt.
0. Innerhalb des `content/`-Verzeichnisses hat jede eigene _Rubrik_ ihr eigenes
   Unterverzeichnis, und jede _Unter_-Rubrik ihr eigenes
   Unter-Unterverzeichnis. Hugo ist es dabei egal, wie tief die
   Unterverzeichnisse verschachtelt werden (Matrioshka-Philosophie).
0. Innerhalb eines jeden Unterverzeichnisses _kann_ es eine `_index.md`
   geben, auch wenn sie vorläufig noch völlig leer ist. Diese Datei wird von
   Hugo für die _Übersichts-Seite_ verwendet. (Siehe unten)
0. Innerhalb eines jeden Unterverzeichnisses _darf_ es ein
   `images`-Verzeichnis geben, in dem alle Bild-Dateien abgelegt werden, die
   auf den Seiten der entsprechenden Rubrik erscheinen sollen.
    1. Auch innerhalb des `image`-Verzeichnisses kann beliebig tief
       geschachtelt werden.
0. Aufbau des Content-Verzeichnisses und Aufbau der Web-Adressen entsprechen
   einander.


Zum letzten Punkt eine Übersicht, wie Webadressen im Browser sich mit
Dateipfaden im Content-Verzeichnis decken. 

- 
   - Webadresse: `http://localhost:1313/about/gemeindekreise`
   - Verzeichnispfad: `content/about/gemeindekreise.md`

<br>

- 
   - Webadresse: `http://localhost:1313/about/unser-pastor`
   - Verzeichnispfad: `content/about/unser-pastor.md`

<br>

- 
   - Webadresse: `http://localhost:1313/aktuell/livestreams`
   - Verzeichnispfad: `content/aktuell/livestreams.md`

<br>

- 
   - Webadresse: `http://localhost:1313/aktuell/predigten/2024-04nTrin`
   - Verzeichnispfad: `content/aktuell/predigten/2024-04nTrin.md`

<br>

- 
   - Webadresse: `http://localhost:1313/aktuell`
   - Verzeichnispfad: `content/aktuell/_index.md`

Das Muster dürfte klar erkennbar sein. Außer beim letzten Beispiel. Da haben
wir den Fall, den ich oben angesprochen habe:

> [!note]
> _Wenn in der Webadresse keine Einzelseite angefordert wird, wird die
> Übersichts-Seite angezeigt, und der Inhalt der Übersichts-Seite findet sich
> (falls von Autoren mitgestaltet) in der `_index.md` des jeweiligen
> Verzeichnisses._

„Falls von Autoren mitgestaltet“ bedeutet, dass eventuell nur wenige
handverlesene Übersichts-Seiten von einem Autor mitgestaltet werden können und
alle anderen vollständig vom „zuständigen Redakteur“ abhängig sind, auch
inhaltlich. Das entspricht guter Praxis. Übersichtsseiten sollen eine
Übersicht über alle Inhalte im Verzeichnis / in der Rubrik bieten – und das ist
in einer guten Redaktion eben die Aufgabe die eines speziell dafür abgestellten
Redakteurs, nicht die eines Autors. Der hat mit seinen eigenen Artikeln genug
zu tun.

