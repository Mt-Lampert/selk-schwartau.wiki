# Shortcodes in diesem Web-Projekt

_Markdown_ ist leider nicht die Sprache, in der Webseiten geschrieben werden.
Das ist HTML, und HTML kann sehr kompliziert sein. Zum Glück, muss man
nachträglich sagen, denn mit HTML kann man 1000 Dinge mehr im Browser
darstellen als mit _Markdown._ Und das mindestens 100 mal schöner.

Hugo ist sich dessen sehr bewusst. Wer sich in HTML auszudrücken versteht, der
kann auch in einer _Markdown_-Datei „einfach so“ HTML-Elemente einbauen – auch
mitten im _Markdown_-Text. (Was leider Sicherheitsrisiken birgt, aber das
würde hier zu weit führen.)

Die meisten Autoren sind in der Regel keine HTML-Profis, brauchen aber manchmal
Möglichkeiten, die nur HTML zu bieten hat. Das einfachste Beispiel sind Bilder,
die nicht „einfach an den linken Rand geklatscht“ werden sollen. (Das einzige,
wozu _Markdown_ bei Bildern in der Lage wäre.) Und genau für solche Fälle sind
in Hugo _Shortcodes_ erfunden worden. 

Man kann _Shortcodes_ verstehen als „magische Bausteine“, so wie man sie z.B.
von MS Word oder OO Writer kennt. In Hugo kann man beliebig viele _Shortcodes_
definieren und in den eigenen _Content_-Dateien einbauen, und Hugo bringt auch
selbst eine Menge [hauseigene
Shortcodes](https://gohugo.io/content-management/shortcodes/) mit, z.B. den
`youtube`-_Shortcode,_ der auch auf der Webseite der Martin-Luther-Gemeinde zum
Einsatz kommt.

## Wie man Shortcodes einsetzt.

Man fügt sie einfach in den eigenen _Markdown_-Text ein. Es gibt allerdings
ein paar Dinge dabei zu beachten:

Als erstes muss man sich den Unterschied zwischen _Inline-Shortcodes_ und
_Block-Shortcodes_ klar machen. _Inline-Shortcodes_ bestehen nur aus einem
einzigen Baustein, der mit `{{<` beginnt und mit `>}}` endet – so wie der
`abstand`-_Shortcode_ (siehe unten)

_Block-Shortcodes_ sind komplexer. Sie können gleichzeitig _Daten_ und einen
_Textblock_ enthalten. Man erkennt sie daran, dass sie eine
_Start-Auszeichnung_ und eine _Abschluss-Auszeichnung haben,_ zwischen denen 
der Textblock steht (Siehe die Beispiele unten.) 

> [!warning]
> Ohne Abschluss-Auszeichnung weiß Hugo nicht, wo der _Block-Shortcode_ endet
> und reagiert immer mit einer intensiven Fehlermeldung!

### `abstand`

```markdown
{{< abstand >}}
```

`abstand` ist der einfachste _Shortcode,_ der für dieses Projekt definiert
wurde. Er sorgt einfach dafür, dass zwischen zwei Elementen (Absätze,
Überschriften, HTML-Blöcke) zusätzlicher Abstand eingefügt wird.

Im Projekt wird `abstand` vor allen Dingen dafür benutzt, um die einzelnen
Inhalts-Blöcke auf der
[Startseite](https://www.selk-schwartau.de/hugo-jamstack-d43a1) ein wenig
deutlicher voneinander abzusetzen.

### `central-box`

`central-box` ist ein _Block-Shortcode._ Das zeigt sich an seiner Benutzung:

```markdown
{{% central-box %}}
Dieser Text steht genau in der Mitte der Webseite.
{{% /central-box %}}
```

1. Zeile 1 ist die Start-Auszeichnung, Zeile 3 ist die Abschluss-Auszeichnung.
2. Beachte, dass bei einem _Block-Shortcode_ die Auszeichnungen mit `{{%` und
   `%}}` geschrieben werden und immer den _Shortcode_-Namen als erste Angabe
   enthalten.
3. Hugo erkennt einen _Abschluss-Auszeichnung_ daran, dass vor dem
   _Shortcode_-Namen ein `/` steht.

Mit diesem Shortcode kann man einen _Markdown_-Block horizontal in der Mitte
der Webseite platzieren. Im Projekt habe ich (MtLam) ihn eingesetzt, um den
Bekenntnistext auf der
[Bekenntnis-Seite](https://www.selk-schwartau.de/hugo-jamstack-d43a1/about/unser-bekenntnis/)
zu formatieren.



### `img-left` und `img-right`

Beide _Shortcodes_ sind _Block-Shortcodes,_ in denen neben dem _Markdown-Block_
auch noch zusätzliche Angaben über das einzubauende Bild gemacht werden müssen.

```markdown
{{% img-right 
   image="../images/unser_gotteshaus-innen_leute__16x9.jpg" 
   alt="kirchraum" 
%}}
Lorem ipsum dolor sit amet consectetuer adipscing elit, sed diam nonumy eirmod
tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At
vero eos et accusam et justo duo dolores et ea rebum. 
{{% /img-right %}}
```

#### Anmerkungen

1. Zeile 1–4 markiert die _Start-Auszeichnung,_ Zeile 8 die
   _Abschluss-Auszeichnung._
2. Zeile 2+3 sind Bild-Informationen. `image` gibt den
   [[Bildpfad|NeuerContent#Bildpfade]] an, `alt` den
   [[Ersatztext|NeuerContent#Bildpfade]]. 
3. Die Zeilen 5–7 sind der _Markdown_-Block, den Hugo in das HTML des
   _Shortcodes_ einbauen wird.

`img-left` und `img-right` bauen aus einem Text (dem Markdown-Block) und einem
Bild eine Art „Tabelle“, in der auf der einen Seite der Text und auf der
anderen Seite (entweder links oder rechts) das Bild zu sehen ist.

Beispiele dafür findet man
[hier](https://www.selk-schwartau.de/hugo-jamstack-d43a1/about/unser-gemeindezentrum/).

### `index-element`

Von allen Projekt-Shortcodes ist `index-element` das komplexeste. Es vereint
ein _Bild,_ eine _Überschrift_ und einen _Markdown-Block_ zu einer Einheit. Die 
[Startseite](https://www.selk-schwartau.de/hugo-jamstack-d43a1) ist eine
einzige Kette von `index-elementen` und `abstand`-Elementen.

`index-element` ist ein _Block-Shortcode_ mit einer ganzen Reihe von
Zusatz-Informationen in der _Start-Auszeichnung._


```markdown
{{% index-element 
  img="./images/YouTubeKanal500.jpg" 
  alt="Youtube-Image" 
  caption="ein Bild-Kommentar"
  link="https://www.youtube.com/@martin-luther-bad-schwartau/streams" 
  title="Gottesdinste im Internet mitfeiern" %}}

Hier ist der _Markdown_-Block. (gekürzt)

{{% /index-element %}}
```

#### Anmerkungen

1. Zeile 1–6 bilden die _Start-Auszeichnung,_ Zeile 8 ist die
   _Abschluss-Auszeichnung._
0. `img` gibt den Pfad für das Bild an, das dieser _Shortcode_ einbauen soll.
   __Wichtig:__ In diesem _Shortcode_ und nur in diesem _Shortcode_ muss die
   Pfadangabe mit `./images` beginnen (einfacher Punkt!), weil es von hier im
   Pfad „keinen Weg nach oben“ gibt.
0. `alt` gibt auch hier einen Ersatztext für das Bild an, falls der Browser das
   Bild nicht finden kann.
0. `caption` ist ein _optionaler_ Kommentar für das Bild. Wenn er fehlt, ist
   das auch in Ordnung.
0. `link` ist ein _optionale_ Angabe auf die Seite, die im Browser angesteuert
   werden soll, wenn der Benutzer auf das Bild klickt. Wenn sie fehlt, passiert
   nichts, wenn man auf das Bild klickt.
0. `title` ist die Überschrift, die zwischen Bild und Text steht.

### `wide-pic`

Mit `wide-pic` wird ein größeres Bild vertikal zentriert ohne eigenen Text in
die Seite eingefügt. Im Projekt habe ich das vor allen dingen Auf der Seite
über [unsere
Orgel](https://www.selk-schwartau.de/hugo-jamstack-d43a1/about/unsere-orgel/)
zu nutzen gewusst.

`wide-pic` ist ein _Inline-Shortcode._

```markdown
{{< wide-pic image="../images/orgel/orgel-manual_600.jpg" alt="orgel-manual" >}}
```

#### Anmerkungen

1. `wide-pic` ist ein _Inline-Shortcode._
0. `img` gibt den Pfad für das Bild an, das dieser _Shortcode_ einbauen soll.
   Hier gelten die üblichen Regeln für [[Bild-Pfade|NeuerContent#Bildpfade]].
0. `alt` gibt auch hier einen Ersatztext für das Bild an, falls der Browser das
   Bild nicht finden kann.

