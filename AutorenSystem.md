
# Zu installieren

## 1. Hugo

[Hugo](https://gohugo.io) ist natürlich das Herzstück dieses Webseiten-Projekts. Grob gesprochen ist Hugo eine Art _Serienbrief-System._ Wer in Word oder Office Writer schon mal einen Serienbrief geschrieben hat, der weiß, dass man Textbausteine, Einzeldaten und Dokumentvorlagen zu hunderten „verschiedener“ Ausgabedokumenten verknüpfen kann. Genau so geht Hugo vor, um aus Kopfzeilen, Fußzeilen, Tabellenvorlagen usw. hunderte „verschiedene“ Webseiten zu erstellen, die alle den gleichen Aufbau haben, weil im Projekt für alles ein einheitliches Layout vorgegeben ist.

> __ACHTUNG:__ Im Folgenden werde ich Eingabezeilen für das Terminal in Linux Mint bzw. die Power-Shell in Windows vorgeben. Beide beginnen jeweils mit einem „komischen Zeichen“ – '`$`' bei einem Linux-Terminal und '`>`' bei der Power-Shell. Dieses komische Zeichen bitte __nicht__ mit eingeben; es gehört jeweils zur Eingabeaufforderung und wird vom Terminal bzw. von der Power-Shell bereitgestellt.


Unter Linux Mint gibt es leider viel zu viele verschiedene Möglichkeiten, um die „beste“ Hugo-Version zu installieren. Das offizielle Mint-Paket wird so installiert:

```bash
$ sudo apt install hugo
```

Diese „offizielle“ Hugo-Version von Linux Mint könnte allerdings wirklich nicht die beste Version sein, um mit Hugo im Februar 2024 zu arbeiten. Das muss im Einzelfall geklärt werden.

Unter Windows mit Chocolatey lässt sich Hugo in der Power-Shell wie folgt installieren:

```
> choco install hugo-extended
```

Hier wird offenbar immer die letzte stabile Version installiert und bei Bedarf upgedated.

Nach der Installation lässt sich im Terminal oder in der Power-Shell so prüfen, ob es mit der Installation geklappt hat:

```bash
$/> hugo version
hugo v0.121.2-6d5b44305eaa9d0a157946492a6f319da38de154+extended linux/amd64 ...
```

Hier in meinem Fall war die Ausgabe überwältigend ausführlich. Wichtig sind aber nur `hugo v0.121.2` und der Zusatz `+extended`. Wenn eure Ausgabe ähnlich aussieht, habt ihr es geschafft!


## 2. Git

Um wirklich aktiv in diesem Projekt zu sein, braucht es das Progamm, das als einziges zusammenenarbeiten kann mit der „Projektzentrale“, diesem sog. _Git Repository_ hier auf GitHub. Git ist ein sog. _Versionskontroll-System,_ d.h. es hilft dabei, dafür zu sorgen, dass jeder kleine Fortschritt und jede kleine Änderung genau registriert und dokumentiert wird __und die Entwickler, falls nötig, auch wieder auf eine frühere Version zurückspringen können.__ 

> „Heiliger Bimbam, was hab ich getan?!! Wie konnte das so schiefgehen?!! Und wie komm ich jetzt wieder zurück zu dem Zustand im Projekt, als noch alles funktionierte?!!“ – genau für diese Situation wurde Git entwickelt!)

Auf Linux Mint sollte Git schon von anfang an installiert sein, weil es integraler Bestandteil vieler Linux-Pakete ist.

In einem Terminal lässt sich die Installation auf Linux Mint wie folgt überprüfen:

```bash
$ git version
git version 2.43.0 
```

Unter Windows kann man Git in der Power-Shell mit Hilfe von Chocolatey installieren:

```
> choco install git
```

Unter Windows sieht die Überprüfung in der _Power Shell_ so aus:

```
> git version
```

## 3. Visual Studio Code

Visual Studio Code gilt in der Welt der Programmierer als _eierlegende Wollmilchsau_ – es gibt in der Programmierung fast nichts, wofür diese Entwicklungsumgebung nicht besser geeignet wäre als jedes andere Werkzeug (wenn man von Liebhaber-Umgebungen wie _Vim/Neovim_ bzw. _Emacs_ absieht). Das liegt daran, dass VSC eigentlich ein Webbrowser ist, der sich mit Hilfe von _JavaScript_ praktisch beliebig unbegrenzt erweitern lässt. Es gibt tausende von Zusatzerweiterungen für jeden Programmier- und Editierbedarf.

Für dieses Projekt besonders interessant sind die Erweiterungen für _Git, Markdown, YAML_ und _make_. Diese internen Werkzeuge sind wichtig, um Inhalte vom einfachen Schreiben in funktionierende Webseiten zu überführen. (Hugo ist dabei das ausführende Arbeitstier, das von diesen Werkzeugen gesteuert wird.

Für Linux Mint gibt es eine [Flatpak-Version](https://flathub.org/apps/com.visualstudio.code) von Visual Studio Code. Die kann gerne installiert werden.

Auf Windows kann die Installation in der Power-Shell wieder über _Chocolatey_ erfolgen:

```
> choco install vscode
```

## 4. Pnpm

Pnpm wird gebraucht, um _TailwindCSS_ und damit ein besseres Layout für dieses Projekt zu ermöglichen. Zum Glück scheint es mittlerweile so zu sein, dass die Pnpm-Projektleitung Wege gefunden hat, um bei der Installation dieses Werkzeugs eine Menge Ballast abzuwerfen.

Um Pnpm unter Linux zu installieren, schlägt die [offizielle Webseite]() folgenden Befehl vor:

```bash
$ curl -fsSL https://get.pnpm.io/install.sh | sh -
```

Damit wird ein Shell-Skript von `https://get.pnpm.io/...` heruntergeladen und direkt mit `sh` ausgeführt. Hoffen und beten wir, dass das am Ende wirklich so einfach geht.

Unter Windows hilft natürlich auch hier Chocolatey in der Power-Shell weiter:

```
> choco install pnpm
```

Beim Überprüfen der Installation hilft mal wieder die Versionsabfrage:

```bash
$/> pnpm --version
8.12.0
```

## 5. Make

“We made Make to make your making software make your day.” So haben die Entwickler von _Make_ 1971 ihr Projekt beworben. Ich (MtLam) kann das als glücklicher _make_-Benutzer nur unterschreiben. Von der Idee bis zum fertig programmierten Feature sind häufig dutzende kleiner, nerviger Schritte nötig, die sich immer und immer wieder wiederholen. (Gilt auch für dieses Projekt!).  _Make_ macht die wiederholte Abfolge dieser kleinen Schritte zum Kinderspiel – auch für Autoren, die „nur mal kurz“ zwei Dateien ändern wollen und erwarten, dass diese Änderungen „am besten sofort“ online auf _selk-schwartau.de_ zu sehen sind. 

Ohne _Make_ ist das nicht möglich, mit _Make_ geht es bis zum Hochladen allerdings sehr verlässlich und sehr schnell. Deshalb sollten auch Autoren auf dieses Werkzeug nicht verzichten.

Unter Linux Mint installiert man _Make_ wie folgt:

```bash
$ sudo apt install make
```

Unter Windows hilft natürlich auch hier Chocolatey in der Power-Shell weiter:

```
> choco install make
```

Beim Überprüfen der Installation hilft mal wieder die Versionsabfrage:

```bash
$/> make --version
GNU Make 4.4.1 ...
```
