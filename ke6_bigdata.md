# Big Data: Map Reduce, Hadoop und Spark

In diesem Kapitel des Kurses gehen wir weg von der klassischen parallelen Programmierung mit MPI und OpenMP und beschäftigen uns mehr mit den Themen, die in die Bereiche Grid Computing oder *Big Data* fallen, ein Begriff, der heutzutage in aller Munde ist.
In Deutschland wird Big Data gerne als Sammelbegriff für alles, was mit Digitalisierung und der Erfassung von Daten zu tun hat, verwendet.


:::{admonition} Lernziele
Nach dem Durcharbeiten dieses Kapitels sollten Sie in der Lage sein:
- die fünf V's von Big Data zu benennen und zu erläutern, was Big-Data-Systeme von klassischen HPC-Systemen unterscheidet.
- das CAP-Theorem zu erklären und den Unterschied zwischen ACID- und BASE-Eigenschaften zu beschreiben.
- das MapReduce-Programmiermodell zu verstehen und Map- sowie Reduce-Funktionen für einfache Probleme zu formulieren.
- die Architektur von Hadoop zu beschreiben, insbesondere die Rollen von HDFS (Namenode, Datanode), dem Job-Tracker und Task-Tracker.
- Lese- und Schreiboperationen in HDFS sowie den Replikationsmechanismus zu erläutern.
- die Einschränkungen von Hadoop v1 zu nennen und zu erklären, wie YARN diese behebt.
- die Grundarchitektur einer Spark-Anwendung (Treiberprozess, Ausführungsprozesse, Clustermanager) zu beschreiben.
- den Unterschied zwischen engen und breiten Transformationen sowie das Konzept der Lazy Evaluation in Spark zu erklären.
- RDDs als grundlegende Datenabstraktion in Spark zu beschreiben und deren Vorteile gegenüber klassischen MapReduce-Ansätzen zu verstehen.
:::

Die zunehmende Digitalisierung und der Einfluss der Sammlung, Nutzung, Verwertung, Vermarktung und vor allem Analyse der digitalen Daten wird heute häufig für einen grundlegenden gesellschaftlichen Wandel – respektive Umbruch – verantwortlich gemacht.
Auch wenn diese Punkte sicher wichtig sind und diskutiert werden sollten, wollen wir uns in diesem Kurs vor allem mit den technologischen Herausforderungen von Big Data beschäftigen, denn die Verarbeitung großer Datenmengen ist auch eine große Herausforderung an die Computerarchitektur und erfordert neue Programmiermodelle und Frameworks.

## Big Data: Definition und Anforderungen an Big Data Systeme

Um den Begriff Big Data etwas greifbarer zu machen, wurden von Forscherinnen und Forschern einige Merkmale festgehalten, die Big Data definieren.
Diese werden oft als die fünf V's von Big Data bezeichnet.
1. Volumen (*volume*) : Big Data bezieht sich auf das enorme Datenvolumen, so dass die Datenmenge die Speicher- und Verarbeitungsanforderungen übersteigt.
   Da es keine spezifische Unterscheidung über das Datenvolumen gibt, kann das Volumen normalerweise von Terabyte ($10^{12}$ ) bis zu Exabyte ($10^{18}$ ) und darüber hinaus reichen.
   In der Praxis werden oft jedoch auch schon Probleme, die nur einige hundert Gigabyte an Daten umfassen, dazu gezählt.
2. Schnelligkeit (*velocity*) : Daten werden in einem sehr schnellen Tempo erzeugt.
   Die hohe Rate der Datenerzeugung steigert die Bedeutung der Daten.
   Die hohe Geschwindigkeit der Daten lässt sich an der Tatsache ablesen, dass ein großer Teil der genutzten Daten aus der jüngsten Vergangenheit stammt.
3. Vielfältigkeit (*variety*): Die betrachteten Daten können aus zahlreichen Quellen stammen, z.
   B.
   Webprotokollen, Geräten aus dem Internet der Dinge (IoT), URLs, Tweets oder Ähnlichem.
   Ebenso können die Daten verschiedene Formate haben, wie z.
   B.
   Comma Separated Values(CSV), Tabellen, Textdokumente und Diagramme.
   Außerdem können sie entweder strukturiert, halbstrukturiert oder unstrukturiert sein.
4. Wahrhaftigkeit (*veracity*): Die Daten können in Bezug auf ihre Wahrhaftigkeit variieren, d.h. die betrachteten Daten können inkonsistent oder über alle Replikate hinweg sehr konsistent sein; sie können nutzlos sein oder können von hohem Wert sein.
   Wahrhaftigkeit bezieht sich auf die Vertrauenswürdigkeit, Genauigkeit oder Authentizität von Daten.
5. Wert (*value*): Die Daten müssen von hohem Wert sein, d.h. veraltete Daten haben einen begrenzten Wert.

In anderer Literatur und anderen Quellen wie Internetseiten finden sich auch manchmal nur die drei V's (Velocity, Variety und Volume) oder die sechs bis sieben V's.
Hier kommen dann noch Visualisierung (*Visualisation*) und Veränderlichkeit (*Variability*) hinzu.
Veränderlichkeit ist etwas anderes als Vielfältigkeit.
Als Beispiel: Ein Coffeeshop kann sechs verschiedene Kaffeemischungen anbieten, was man als Vielfältigkeit bezeichnen kann - aber wenn man jeden Tag das Gleiche bestellt, der Kaffee aber dennoch jeden Tag anders schmeckt, ist das Veränderlichkeit.
Das Gleiche gilt für Daten.
Wenn sich die Bedeutung ständig ändert, kann das die Arbeit mit Daten erheblich erschweren.

Wie man hier schon sieht, ist die genaue Definition von Big Data gar nicht so einfach und alles andere als fest, Sie sollten sich davon aber nicht verunsichern lassen.
Welche Definition die Richtige ist, hängt dabei sehr häufig von der Problemstellung ab, und der Person, die sich damit beschäftigt.
Daher, wenn Sie irgendwann einmal auf noch mehr mögliche V's treffen, lassen Sie es uns gerne wissen - dann können wir es hier ergänzen.

### Anforderungen
Im Gegensatz zu klassischen HPC-Systemen, deren Ziel es vor allen Dingen ist, eine Applikation, wie z.B. eine Simulation, möglichst schnell und effizient zu lösen, sind die Anforderungen an ein Big Data System deutlich andere.
Aus diesem Grund ist das Framework, welches in Big Data Systemen genutzt wird, häufig viel umfangreicher und komplexer.
Viele Dinge werden dem Entwickler oder der Entwicklerin dabei auch von der Laufzeitumgebung abgenommen.
Das bedeutet: Während das System komplexer ist, ist die Verwendung meist einfacher.

Dies erlaubt häufig eine effizientere Entwicklung von großen Applikationen, welche aber häufig auch auf Kosten der Performance geht.
Große, numerische Simulationen sollte man z.B. nicht mit einem Big Data System berechnen, da hier viel Performance verloren geht.

Ein wichtiges Thema bei Big Data Systemen ist die Fehlertoleranz oder Ausfallsicherheit.
Während bei einem MPI-Programm der Ausfall eines Knotens oder der Verbindung zwischen zwei Knoten in der Regel bedeutet, dass die ganze Applikation terminiert, ist bei Big Data Systemen die Zuverlässigkeit und die Fehlertoleranz ein wichtiger Aspekt.
In der Regel sind Big Data Systeme in der Lage, auch beim Ausfall wichtiger Komponenten weiterzuarbeiten und verlorene Ergebnisse wiederherzustellen.
Hierbei ist der Umgang mit Konsistenz und der Gewährleistung der Aktualität von Daten wichtig.
In der Literatur werden zwei Arten von Systemen genannt:
1. Transaktionale Systeme: Dies sind die Systeme, die die Transaktionsverarbeitung unterstützen.
   Diese Systeme halten sich an die ACID-Eigenschaften (atomicity, consistency, isolation, durability).
   Sie verfügen über ein geeignetes Schema; die Daten für jede Transaktion sind eindeutig identifizierbar.
2. Analytische Systeme: Solche Systeme haben nicht unbedingt ACID-Eigenschaften.
   Folglich halten sich die Daten nicht unbedingt an ein korrektes Schema.
   Sie können Duplikate, fehlende Werte usw.
   enthalten.
   Solche Systeme eignen sich besser für die Analyse von Daten.


:::{figure} Bilder/cap.png
:figclass: margin
:label: fig:cap

Beispiel für das CAP-Theorem
:::

Traditionell wird der Begriff Big Data mit analytischen Systemen in Verbindung gebracht, insbesondere deshalb, weil solche Systeme keine starke Konsistenz erfordern und schematafreie Daten mit Duplikaten, Mehrfachformatierungen und fehlenden Werten aufweisen und behandeln können.

### Das CAP-Theorem

Ursprünglich argumentierte die Datenbankgemeinschaft, dass der Mangel an Konsistenz und Normalisierung in Big-Data-Systemen eine große Einschränkung darstellt.
Später war man jedoch der Meinung, dass Big-Data-Systeme keine starke Konsistenz aufrechterhalten müssen und das CAP-Theorem nutzen können, um den Vorteil einer entspannten Konsistenz und verbesserten Leistung zu nutzen.

Das CAP-Theorem wurde von Eric Brewer vorgeschlagen.
Der Grundgedanke des CAP-Theorems ist, dass es in einem verteilten System drei wichtige Eigenschaften gibt, nämlich Konsistenz, Verfügbarkeit und Partitionstoleranz (CAP, *Consistency, Availability, Partition tolerance*).
Das CAP-Theorem besagt, dass im Falle einer Partition (oder eines Netzwerkausfalls) Konsistenz und Verfügbarkeit nicht gleichzeitig gewährleistet werden können.
Das heißt, wenn ein Netzausfall auftritt und das Netz partitioniert ist, kann ein verteiltes System entweder die Konsistenz oder die Verfügbarkeit, aber nicht beides garantieren.
Liegt kein Netzausfall vor, kann ein verteiltes System sowohl Verfügbarkeit als auch Konsistenz gewährleisten.

Das Prinzip ist in Abbildung {ref}`fig:cap` dargestellt.
Im ersten Bild ist alles in Ordnung, der Nutzer $1$ schreibt den Wert $x=100$ und Nutzerin $2$ liest genau diesen Wert.
In den nächsten beiden Abbildungen ist die Netzwerkverbindung zwischen den beiden Klienten gestört.
In diesem Fall gibt es zwei Möglichkeiten: in der zweiten Abbildung kann Nutzer $1$ den Wert aktualisieren, das System ist also für ihn verfügbar.
Aber durch das gestörte Netzwerk liest Nutzerin $2$ nun einen alten Wert für $x$.
In diesem Fall ist die Konsistenz nicht gewährleistet.
Im letzten Fall kann Nutzer $1$ den Wert nicht aktualisieren, das System ist also nicht verfügbar.
Dafür bleibt der Wert für $x$ über das System konsistent.

Viele Big-Data-Systeme nutzen das CAP-Theorem, um Verfügbarkeit auf Kosten der Konsistenz zu gewährleisten, auch wenn es hier Ausnahmen gibt.
Sie beruhen eher auf den BASE-Eigenschaften, als auf ACID.
BASE ist ein Akronym für *basically available soft state eventual consistency*.
BASE bedeutet, dass Big-Data-Systeme im Falle eines Netzwerkausfalls dazu neigen, bei der Konsistenz, Kompromisse einzugehen, um die Verfügbarkeit zu gewährleisten.
Die drei Eigenschaften eines BASE-Systems kann man so verstehen:
- Grundsätzlich verfügbar (*basically available*: Anstatt eine sofortige Konsistenz zu erzwingen, stellen die von BASE modellierten NoSQL-Datenbanken die Verfügbarkeit der Daten sicher, indem sie über die Knoten des Datenbank-Clusters verteilen und replizieren.
- Weicher Zustand (*soft state*): Aufgrund der fehlenden, sofortigen Konsistenz können sich die Datenwerte im Laufe der Zeit ändern.
  Das BASE-Modell bricht mit dem Konzept einer Datenbank, die ihre eigene Konsistenz durchsetzt und diese Verantwortung an die Entwickler delegiert.
- Abschließend konsistent (*eventually consistent*): Die Tatsache, dass BASE keine sofortige Konsistenz erzwingt, bedeutet nicht, dass sie nie erreicht wird.
  Irgendwann wird das System wieder in einen konsistenten Zustand wechseln.
  Solange Inkonsistenzen bestehen, können die Daten weiterhin gelesen werden, auch wenn sie möglicherweise nicht der Realität entsprechen.

Die Vorstellung dahinter ist leicht nachzuvollziehen: Bei kritischen Systemen, bei denen es z.B. um die Buchung von Plätzen in einem Flugzeug geht oder Banktransaktionen, ist die Konsistenz der Daten wichtig.
Bei Systemen, in denen es um die Analyse großer Datenmengen, z.B. das Buchungsverhalten der Passagiere geht, ist es nicht so schlimm, wenn die Daten zwischenzeitlich nicht konsistent sind.
Hier wird dann ein größerer Schwerpunkt auf die Verfügbarkeit gelegt.

### Aufbau eines Big Data Clusters

Im Prinzip ist es möglich, einen HPC-Cluster auch für Big-Data-Anwendungen zu verwenden und umgekehrt.
Es gibt auch Implementierungen von MapReduce (auf das wir später eingehen) die intern MPI verwenden (allerdings haben diese es selten über die Forschung hinaus zur Anwendung gebracht) – und die Versuche, HPC-Aufgaben mit Hilfe von Big-Data-Systemen zu lösen.
Es geht in allen Fällen immer darum, ein großes Problem parallel zu verarbeiten.
Da jedoch die sonstigen Anforderungen an die Systeme sehr unterschiedlich sind, ist auch die Architektur der Cluster häufig an einigen Punkten unterschiedlich.
Der wichtigste Unterschied ist dabei der Festplattenspeicher, genauer gesagt das Dateisystem.
Bei Big-Data-Systemen, welche z.B.
HDFS (hadoop distributed file system) verwenden, befinden sich die Daten auf den Rechenknoten, während sie in HPC-Clustern in der Regel auf separaten, für die Speicherung vorgesehenen Knoten, in einem parallelen Filesystem (z.B.
Lustre, GFPS oder BeeGFS) liegen und von dort gelesen oder beschrieben werden.
In HPC-Clustern entlastet das dedizierte Speichersubsystem die Rechenknoten.
Der leistungsfähigere Speicher verfügt über eine starke Netzwerkanbindung und bringt daher in vielen Fällen eine sehr gute Leistung.
Allerdings ist dies auch eine sehr teure Lösung, da die Anbindung des Speichers über ein besonderes Netzwerk geschieht.
Dafür sind alle Daten in der Regel auf allen Knoten gleich gut (also schnell) verfügbar .
Bei Big-Data-Anwendungen überwiegt dafür oft die bessere Datenlokalisierung und die Vermeidung von Konflikten mit dem globalen gemeinsamen Speichersubsystem, da versucht wird, die Daten dort zu verarbeiten, wo sie auch gespeichert sind.

:::{figure} Bilder/HPC_CLUSTER.png
:figclass: margin

Ein klassischer HPC Cluster mit einem parallelen Dateisystem
:::


:::{figure} Bilder/HDF_CLUSTER.png
:figclass: margin

Ein klassischer Big Data Cluster mit einem verteilten Dateisystem
:::

Während bei HPC-Systemen die Netzwerke sowohl eine hohe Bandbreite als auch eine geringe Latenz aufweisen müssen, liegt der Schwerpunkt in Big-Data-Systemen häufig in einer hohen Bandbreite.
Dabei ist der Speicher und das Netwerk bei einem Big-Data-System auch deutlich günstiger und einfacher zu erweitern.

Wir werden uns als Nächstes mit MapReduce beschäftigen, was eines der ersten Modelle für die Arbeit mit Big Data ist, bevor wir uns mit Hadoop und Spark ein paar konkrete Systeme genauer ansehen

## MapReduce
MapReduce ist ein von Google vorgestelltes Programmiermodell und eine dazugehörige Implementierung zur Verarbeitung und Erzeugung großer Datensätze.
Programme, die im MapReduce-Stil geschrieben werden, können automatisch parallelisiert und so auf einem sehr großen Cluster ausgeführt werden.
Die Parallelität entsteht dabei dadurch, dass eine große Datenmenge in viele Teilmengen aufgeteilt wird, welche dann parallel von mehreren Prozessoren bearbeitet werden.
Das Laufzeitsystem kümmert sich automatisch darum, dass die Menge der Daten auf die einzelnen Prozessoren verteilt wird.
Die Idee hinter diesem Programmiermodell ist es, eine einfache Schnittstelle zu bieten, welche die Details der Parallelisierung, Fehlertoleranz und Datenverteilung in eine Bibliothek auslagert und somit den Entwickler entlastet.

### Das MapReduce-Programmiermodell
Das Programmiermodell von MapReduce ist inspiriert von den *map*- und *reduce* Befehlen, wie es sie zum Beispiel in Lisp und anderen funktionalen Programmiersprachen gibt.

MapReduce definiert eine Funktion, welche aus einer Liste von Schlüssel-Wert-Paaren (Eingabeliste) eine neue Liste von Schlüssel-Wert-Paaren (Ausgabeliste) berechnet:


$$
(K\times V)^* \rightarrow (L\times W)^*
$$

$$
[(k_0,v_0),..., (k_n, v_n)] \rightarrow [(l_0, w_0), ..., (l_m, w_m)]
$$


> **Wenn $A$ und $B$ Mengen sind, so ist mit $A \times B$ die Menge aller Paare $(a, b)$ gemeint, wobei $a\in A$ und $b\in B $(kartesisches Produkt).
**


> **Wenn $M$ eine Menge ist, so ist mit $M^{*}$ die Menge aller endlichen Listen mit Elementen aus $M$ gemeint (angelehnt an den Kleene-Stern) – die Liste kann auch leer sein.**

Um ein MapReduce-Programm zu schreiben, muss der Entwickler oder die Entwicklerin zwei Funktionen definieren: Map und Reduce.
Die Map-Funktion beschreibt, wie ein Eingangs-Schlüssel-Wert-Paar in eine Liste von Zwischen-Schlüssel-Wert-Paaren umgewandelt wird.

Map bildet ein Paar, bestehend aus einem Schlüssel $k$ und einem Wert $v$, auf eine Liste von neuen Paaren $(l_{r},x_{r})$ ab, welche die Rolle von Zwischenergebnissen spielen.
Die Werte $x_{r}$ sind vom gleichen Typ wie die Endergebnisse $w_{i}$.
Bei MapReduce arbeitet man normalerweise mit mehr als einem Eingabe-Schlüssel-Wert-Paar.


$$
(k_i, v_i)\rightarrow [(l_{0i}, x_{0i}), ..., (l_{rk}, x_{rk})]
$$

Bevor die Reduce-Phase starten kann, müssen die Ergebnisse der Map-Phase nach ihrem neuen Schlüssel $l$ in Listen $T_{l}$ gruppiert werden.
Die Reduce-Funktion definiert, wie die Zwischenwerte, die mit demselben Zwischenschlüssel verknüpft sind, miteinander kombiniert werden sollen und erzeugt eine Liste der Ausgabewerte.


$$
(l_m, [y_{0l}, ... , y_{sl}]) \rightarrow  [w_m]
$$

Am besten lässt sich das Prinzip an einem Beispiel verdeutlichen.
Das klassische Beispiel für MapReduce ist `WordCount`.
Bei diesem Beispiel ist es die Aufgabe, die Häufigkeit des Auftretens aller Worte in einer Sammlung von Dokumenten zu bestimmen.
Die Eingangsschlüssel sind die Namen der Dokumente, der Eingabewert ist der Inhalt des jeweiligen Dokuments.
Die Ausgabe-Schlüssel sind die Worte und der Ausgabewert die Anzahl ihres Vorkommens in den Dokumenten.
Für dieses Beispiel lässt sich die Map-Funktion wie folgt beschreiben:

```{code-block} c
:caption: Map-Funktion
map(String key, string value):
    for each word w in value:
        EmitIntermediate(w, 1)
```

Wichtig ist an dieser Stelle zu verstehen, wie mit doppelten Schlüsseln umgegangen wird.
Nehmen wir an, eines der Dokumente, dessen Worte wir zählen wollen, ist das Deutsche Grundgesetz.
Der erste Paragraf lautet:


> Die Würde des Menschen ist unantastbar.
> Sie zu achten und zu schützen ist Verpflichtung aller staatlichen Gewalt.


Daraus wird im Map-Schritt folgende Schlüssel-Wert-Liste erstellt:


```text
[(Die, 1), (Würde, 1), (des, 1), (Menschen, 1),
 (ist, 1), (unantastbar, 1), (Sie, 1), (zu, 1),
 (achten, 1), (und, 1), (zu, 1), (schützen, 1),
 (ist, 1), (Verpflichtung, 1), (aller, 1),
 (staatlichen, 1), (Gewalt, 1)]
```


In diesem Beispiel kommen einige Worte doppelt vor, z.B.
*zu*.
Für jedes Vorkommen des Wortes wird aber ein neues Schlüssel-Wert-Paar erzeugt.
Das Zusammenzählen passiert erst in der Reduce-Funktion.
Diese Schlüssel-Wert-Paare der Map-Schritte werden der MapReduce-Bibliothek gegeben, die in einem Zwischenschritt die Werte zu einer Schlüssel-Wert-Liste zusammenfasst:

```text
(und, [1]) (zu, [1, 1])
(ist, [1, 1])
```


Die Reduce-Funktion sieht z.B.
für das `WordCount`
Beispiel wie folgt aus.


```{code-block} c
:caption: Reduce-Funktion
reduce(String key, iterator values):
    result = 0
    for each v in values:
        result += v
    Emit(result)
```

Die Reduce-Funktion nimmt also die einzelnen Schlüssel-Wert-Listen und fasst die einzelnen Werte, die zu einem Schlüssel gehören, zusammen.
Als Ergebnis gibt sie den zu einem Schlüssel gehörenden Wert zurück, in unserem Fall ein Wort und die Anzahl, wie häufig dieses Wort vorkommt.
Durch MapReduce lassen sich viele Probleme, die auf diese Art zu beschreiben sind, recht einfach implementieren und können dann automatisch parallelisiert werden.
Wie das funktioniert, werden wir im Folgenden erläutern.

:::{exercise} Selbsttestaufgabe 1
Für Suchmaschinen hängt der Rang einer Webseite von einer Reihe von Faktoren ab.
Einer der wichtigsten Faktoren bei der Berechnung des Seitenrangs ist die Anzahl der eingehenden Links zu einer Webseite.
Dies kann man auch mit Map-Reduce bestimmen.
Skizzieren Sie die Lösung.
Die Eingabe ist eine Liste von Webseiten und die ausgehenden Links.
Die Ausgabe sollen die eingehenden Links für eine Webseite sein.
:::

### Parallelisierung in MapReduce
In Abbildung {ref}`fig:mapreduce` ist der Datenfluss eines klassischen MapReduce-Programms dargestellt.
Die Map- und die Reduce-Phase lassen sich sehr gut parallelisieren.
In der Map-Phase bekommt jeder Arbeiter (Worker) einen Teil der Eingabedaten.
Diese können dann völlig unabhängig voneinander bearbeitet werden.

:::{figure} Bilder/mapreduce.png
:label: fig:mapreduce

Datenfluss bei einem MapReduce-Programm
:::

Für die Performance einer MapReduce-Implementierung ist die *Shuffle*-Phase am wichtigsten.
Bevor die Reduce-Phase starten kann, müssen die Ergebnisse der Map-Phase nach ihrem neuen Schlüssel gruppiert werden.
In der Reduce-Phase werden dann die einzelnen Schlüssel auf die Arbeiter verteilt, die unabhängig voneinander die Reduktion für die einzelnen Schlüssel durchführen können.
Werden Map und Reduce verteilt auf mehreren Systemen ausgeführt, bedeutet dies häufig einen massiven Austausch von Daten zwischen den einzelnen Instanzen.
Der Nutzer selber hat jedoch recht wenig Einfluss auf diesen Austausch von Daten, in der Regel ist dies nur über die Gestaltung der Schlüssel möglich.

Umgekehrt bedeutet das, dass die *Shuffle*-Phase gut optimiert sein muss um Anwendungen, die nach dem MapReduce-Prinzip entworfen sind, zu beschleunigen.
Im Folgenden werden wir uns etwas genauer mit einer der ersten offenen Implementierungen von MapReduce beschäftigen, nämlich Hadoop.

## Hadoop


:::{figure} Bilder/Hadoop1Stack.png
:figclass: margin
:label: fig:HadoopStack

Der Hadoop Stack V.1
:::

Auch wenn Google den ursprünglichen Artikel zu MapReduce veröffentlichte und eine eigene Implementierung hat, wurde die OpenSource Plattform *Hadoop* schnell die am weitesten verbreitete Implementierung und hat sich seitdem stets weiterentwickelt.
Die Stärke von Hadoop liegt in der Tatsache, dass das Framework auf Hunderte oder Tausende von Knoten skaliert werden kann, die aus handelsüblicher Hardware bestehen.
Das Hadoop-Framework ist in der Lage, sich von Problemen, wie z.B. dem Ausfall von Knoten oder Festplatten, zu erholen und erfüllt damit die wichtige Eigenschaft der Fehlertoleranz.
Hadoop besteht aus mehreren Komponenten, die für die Speicherung, Überwachung und Verarbeitung auf verschiedenen Ebenen zuständig sind.

Abbildung {ref}`fig:HadoopStack` zeigt das Schichtenmodell des Hadoop-Ökosystems.
HDFS (*Hadoop Distributed File System*) bietet ein zuverlässiges Speichersystem, während MapReduce als Standardprogrammiermodell dient.
MapReduce führt Berechnungen mit den im HDFS gespeicherten Daten durch.
MapReduce und HDFS werden dabei kombiniert, um Datenlokalität zu fördern.
Auf MapReduce aufbauend sind *Pig* und *Hive* weitere Komponenten von Hadoop.
Dabei handelt es sich um Erweiterungen von MapReduce, die eine skriptbasierte Abfrage und Verarbeitung von Daten erlauben.
*Mahout* ist eine MapReduce-Bibliothek, die maschinelle Lernalgorithmen implementiert. *HBase* ist eine spaltenorientierte NoSQL-Datenbank, die auf HDFS aufbaut, während *Oozie* ein Werkzeug für Workflows ist.
Der Zweck von *Zookeeper* ist die Verwaltung und Synchronisierung der Konfiguration.
Wir werden auf einige dieser Komponenten genauer eingehen, eine ausführliche Beschreibung aller Komponenten würde jedoch den Rahmen des Kurses sprengen.

###  Hadoop Distributed File System
Zunächst wollen wir uns mit dem Hadoop Distributed File System (HDFS) beschäftigen, da dies ein wichtiger Bestandteil von Hadoop und weiteren Big-Data-Systemen ist und in allen Workflows eine wichtige Rolle spielt.

:::{figure} Bilder/hdfs.png
:label: fig:hdfs

Hadoop Distributed File System
:::

Abbildung {ref}`fig:hdfs` zeigt die Architektur von HDFS.
Das HDFS verwendet die Festplatten der Knoten als Speicherplatz für Hadoop.
Die Daten im HDFS werden in Form von Blöcken gespeichert, die über den Cluster verteilt und repliziert werden.
Der *Namensknoten* (*Namenode*) speichert *Metadaten* oder Informationen über Blöcke, während die Daten auf den *Datenknoten (Datanodes)* gespeichert werden.
Da es nur einen einzigen Namensknoten gibt, hängt die Leistung des HDFS-Clusters stark von der Kapazität und den Fähigkeiten des Namensknotens ab.

Die Abbildung {ref}`fig:hdfs` zeigt vier Blöcke, die über den Cluster verteilt sind.
Standardmäßig wird in HDFS jeder Block dreimal repliziert.
Ein Block ist standardmäßig 128 MB groß.
Sowohl die Anzahl der Kopien als auch die Größe eines Blocks kann jedoch verändert werden.
Eine kleinere Blockgröße würde zu mehr Blöcken und damit auch zu mehr Metadaten führen.
Eine größere Blockgröße würde insgesamt zu weniger Blöcken führen, was aber auch die Parallelität bei der Arbeit mit den Daten einschränken würde.


:::{exercise} Selbsttestaufgabe 2
Nehmen Sie an, Sie haben drei Dateien mit der Größe 424 MB, 1451 MB und 351 MB, welche in einem Hadoop Cluster gespeichert werden sollen.
Wie viele Blöcke werden jeweils insgesamt bei einer Blockgröße von 64/128/256 MB erzeugt?
Wie viel Speicher nehmen die Daten insgesamt ein, wenn 2 bzw.
3 Kopien pro Block erzeugt werden?
Wir gehen dabei davon aus, dass ein Block immer genau die Blockgröße hat, d.h. wenn die Daten kleiner sind, wird trotzdem ein ganzer Block Speicher benötigt.
:::

Ein HDFS-Cluster kann aus ein paar Tausend Datenknoten und einem einzigen Namensknoten bestehen.
Um den Cluster zu verwalten, empfängt der Namensknoten periodisch Herzschlag-(*Heartbeat*)-Nachrichten von allen Datenknoten.
Eine Herzschlag-Nachricht besagt, dass ein Datenknoten aktiv ist und die Blöcke, die auf ihm gespeichert sind, verfügbar sind.
Standardmäßig werden die Herzschlag-Nachrichten nach jeweils drei Sekunden gesendet.
Wenn der Namensknoten keine Herzschlag-Nachricht von einem Datenknoten erhält, markiert er diesen als nicht verfügbar.
Außerdem ergreift der Namensknoten die Initiative, um Kopien der Blöcke zu erstellen, die auf dem ausgefallenen Knoten gespeichert wurden.

Neben der „Ich bin am Leben“ -Nachricht informiert eine Herzschlag-Nachricht eines Datenknotens den Namensknoten über verschiedene andere Statistiken, darunter die Gesamtspeicherkapazität, den Prozentsatz des genutzten Speicherplatzes und die Anzahl der gleichzeitig bestehenden Verbindungen.
Diese Statistiken werden vom Namensknoten für die Ressourcenzuweisung verwendet.

Ein HDFS-Cluster ist unausgewogen, wenn die Blöcke nicht gleichmäßig über alle Knoten des Clusters verteilt sind.
Wenn ein Cluster unausgeglichen ist, kann der Namensknoten initiieren, Kopien zwischen den Knoten zu transferieren, um die Last auszugleichen.

### Lese- und Schreiboperationen
Wenn ein Client eine Datei aus einem HDFS-Cluster lesen möchte, sendet er eine Leseanforderung an den Namensknoten, um den Speicherort der Datenblöcke zu erfahren.
Der Namensknoten antwortet mit den Daten über alle vorhandenen Kopien.
Der Client kontaktiert dann den Knoten mit der nächstgelegenen Kopie, um den gewünschten Block zu lesen.

:::{figure} Bilder/hdfs_write.png
:label: fig:hdfswrite

Schreiboperation in HDFS
:::

Zum Schreiben fragt der Client den Namensknoten nach drei möglichen Knoten für Kopien, in denen der gewünschte Block gespeichert werden kann.
Der Client schreibt dann die Daten auf diese drei Knoten in einem Pipeline-Modus.
Das heißt, es wird eine Pipeline erstellt, von der aus jeder Knoten die Schreibanforderung an den nachfolgenden Knoten, welcher eine Kopie erhalten soll, sendet.
Abbildung {ref}`fig:hdfswrite` erläutert den Mechanismus für einen Schreibvorgang: Zunächst stellt der Client die Anforderung an den ersten Knoten.
Dieser gibt dann die Anforderung an den zweiten weiter, welcher dann die Anforderungen an den dritten weitergibt.

Auf diese Weise wird der Vorgang *nur dann* bestätigt, wenn der Schreibvorgang auf allen drei Knoten durchgeführt wurde.
Wenn während des Schreibvorgangs die Pipeline aufgrund eines Fehlers an einem beliebigen Knoten unterbrochen wird, kann der Client vom Namensknoten einen Knoten für eine weitere Kopie anfordern.

### Checkpointing und Wiederherstellung im Fehlerfall
Durch die drei Kopien aller Daten ist das System sehr fehlertolerant, sollte ein Datenknoten ausfallen.
Bei einem Fehler oder einem Ausfall eines Datenknotens würde der Namensknoten auch beginnen, von allen Kopien auf dem ausgefallenen Datenknoten neue Kopien auf den noch lebenden Datenknoten zu erzeugen.
Der Namensknoten existiert jedoch nur einmal und ist daher die Schwachstelle des Systems.

Da der Namensknoten ein *Single Point of Failure* im HDFS ist, gibt es viele Erweiterungen und Verbesserungen, um die Fehlertoleranz zu erhöhen, von denen wir hier zwei kurz vorstellen wollen:

- Sekundärer Namensknoten:  Der Zweck des sekundären Namensknotens ist die Durchführung von Checkpointing.
  Der sekundäre Namensknoten liest in regelmäßigen Abständen die Systemprotokolle des Namensknotens, um eine Sicherung der Metadaten zu gewährleisten.
  Falls der primäre Namensknoten nicht verfügbar ist, kann der sekundäre Namensknoten die Funktion des primären Namensknotens übernehmen.
- Avatar-Namensknoten: Facebook hat Hadoop so modifiziert, dass es einen Avatar-Namensknoten enthält.
  Der Avatarnode ist ein Wrapper um den Namensknoten und einen sekundären Namensknoten in HDFS.
  Der sekundäre-Namensknoten ist dafür verantwortlich, eine exakte Replik des Primären zu erhalten, sodass im Falle eines Ausfalls des Namensknotens der sekundäre Namensknoten mit minimaler Übergangszeit diesen ersetzten kann.
  In diesem Schema schreibt der aktive Avatar alle Transaktionsprotokolle in das Network File System (NFS).
  Diese aktualisierten Informationen werden so auch dem sekundären Namensknoten weitergegeben.
  So bleibt die Übergangszeit für den sekundären Namensknoten minimal.

### MapReduce auf Hadoop
Abbildung {ref}`fig:map_hadoop` veranschaulicht den Ablauf eines MapReduce-Auftrags auf Hadoop.
Aus der Abbildung ist ersichtlich, dass die Eingabe, also die Daten, für ein MapReduce-Programm aus dem HDFS stammt.
Die Daten müssen also dort gespeichert sein.

:::{figure} Bilder/mapreduce_hadoop.png
:label: fig:map_hadoop

MapReduce auf Hadoop
:::

Ein MapReduce-Cluster besteht aus einem Job-Tracker und vielen Task-Trackern, die auf den Arbeitsknoten laufen.
Der Job-Tracker dient als Master-Knoten für den MapReduce-Cluster.
Er initiiert und weist Aufgaben den Arbeitsknoten zu.
Ein MapReduce-Auftrag besteht, wie wir bereits gezeigt haben, aus einer Reihe kleinerer und unabhängiger Aufträge, die als Tasks bezeichnet werden.
Jeder Arbeitsknoten kann unabhängig einen solchen Task ausführen.
In der Regel besteht ein MapReduce-Auftrag aus mehreren Map-Tasks und einem bis wenigen Reduce-Tasks.
Wie bereits dargestellt, sind die Reduce-Tasks von der Fertigstellung der Map-Tasks abhängig.

Nach der Übermittlung eines MapReduce-Jobs liest der Job-Tracker aus, welche Daten aus dem HDFS benötigt werden und teilt diese Daten den Arbeitsknoten zu.
Bei der Zuweisung von Datenteilen an Arbeitsknoten versucht der Job-Tracker die Lokalität der Daten zu nutzen.
Das heißt, es werden bevorzugt Arbeitsknoten ausgewählt, bei denen die Daten lokal auf dem Knoten liegen.
Die Datenlokalisierung schont die Netzwerkbandbreite und reduziert die Datenübertragungszeit.

Jeder Arbeitsknoten verfügt über einen speziellen Prozess, der als Task-Tracker bezeichnet wird.
Der Zweck des Task-Trackers ist die Kommunikation mit dem Job-Tracker.
Ein Task-Tracker führt Aufgaben in einer isolierten Umgebung über die JVM (*Java Virtual Machine*) aus.
Die Verwendung der JVM ermöglicht eine Isolierung, sodass im Falle eines Fehlers oder einer Störung der eigentliche Knoten geschützt bleibt und nur der Task ausfällt.

Die Arbeitsknoten senden regelmäßig Aktualisierungen und den Fortschritt der Aufgabenausführung über die Task-Tracker an den Job-Tracker.
Wenn der Job-Tracker für eine bestimmte Zeit keine Aktualisierung von einem bestimmten Task-Tracker erhält, weist er die Aufgabe einem anderen Knoten zu, wobei er davon ausgeht, dass der erste Knoten nicht mehr verfügbar ist.
Dieser Vorgang wird als Nachzügler-Erkennung bezeichnet.

Als Dateneingabe in der Map-Phase werden die Daten in Form von Schlüssel-Wert-Paaren aus dem HDFS gelesen.
Während der Map-Phase wird die Ausgabe der Map-Tasks in Form von Schlüssel-Wert-Paaren in das *lokale* Dateisystem des Arbeitsknotens geschrieben, welches nicht Teil des HDFS ist.
Das geschieht folgendermaßen: Zunächst werden die Daten in einem lokalen Puffer im Hauptspeicher gesammelt.
Wenn der Puffer einen Schwellwert erreicht (z.B. 80 %), beginnt der Task, die Daten auf der Festplatte des Arbeitsknotens, auf dem dieser Map-Task läuft,   zu verteilen.
Bevor die Daten auf die Festplatte geschrieben werden, werden sie zunächst partitioniert.
Innerhalb jeder Partition werden die Daten (im Arbeitsspeicher) nach den Schlüsseln sortiert.
Die sortierten Partitionen werden dann wieder zusammengeführt, während sie auf die Festplatte geschrieben werden.
Dieser Vorgang wird als *Shuffle*- und *Merge*-Phase bezeichnet.
In dieser sortierten Form kann der Reduce-Task die Daten später weiter verarbeiten.

Da die Ausgabe des Map-Tasks nur temporäre Ergebnisse sind, würde der Aufwand des mehrfachen Kopierens, wie es bei einem Schreiben in das HDFS nötig wäre, unnötig das Netzwerk belasten.
Aus diesem Grund werden sie nur auf dem lokalen Speicher der Knoten abgelegt.

Ein Reduce-Task sammelt die Daten von allen zugehörigen Map-Tasks ein.
Der Prozess der Datenübertragung von den Map-Tasks zum Reduce-Task wird als Kopieren bezeichnet.
Da die Map-Tasks die Datenverarbeitung zu verschiedenen Zeitpunkten abschließen können, wird der Kopiervorgang unabhängig und parallel von verschiedenen Map-Tasks gemeinsam mit dem Reduce-Task ausgeführt.
Sobald der Kopiervorgang abgeschlossen ist, werden die Daten auf der Seite des Reduce-Tasks zusammengeführt.
Der Prozess des Zusammenführens aufseiten des Reduce-Tasks wird auch als Sortieren bezeichnet.

### Partionierer
Bisher haben wir die Möglichkeit von vielen Map-Tasks und einem Reduce-Task erörtert.
Wenn jedoch die Anzahl der Schlüssel-Wert-Paare groß ist oder die Reduce-Phase rechenintensiv ist, kann es mehr als einen Reduce-Task geben.
In diesem Fall wird die Anzahl der Schlüssel-Wert-Paare auf mehrere Reduce-Tasks aufgeteilt.
Die Aufgabe der Aufteilung der Schlüssel wird durch eine Partitionierungsfunktion erledigt.

### Kombinierfunktion
Wie schon im Abschnitt über MapReduce erläutert, führen die Mapper eigentlich die Aggregation nicht lokal durch, sodass eventuell das gleiche Schlüssel-Wert-Paar mehrfach übergeben wird.
Das erzeugt jedoch zusätzlichen Overhead beim Schreiben der Ausgabe des Map-Tasks auf die lokale Festplatte.
Außerdem verbraucht es auch zusätzliche Netzwerkbandbreite.
Da beide Vorgänge langsam sind, ist die Gesamteffizienz von MapReduce davon beeinflusst.

Um dieses Problem zu lösen, wird beim Map-Task oft eine Kombinierfunktion eingeführt.
Die Aufgabe dieser Funktion besteht darin, eine lokale Reduktion durchzuführen.
Das heißt, Werte mit ähnlichen Schlüsseln werden lokal bei jedem Map-Task reduziert.
Aus diesem Grund wird eine Kombinierfunktion auch als *Mini-Reduce-Task* bezeichnet.
Bei einer Operation, die sowohl assoziativ als auch kommutativ ist (z.B.
Addition oder Multiplikation), sind Reduce-Task und Kombinierfunktion austauschbar.

Da eine Kombinierfunktion optional ist, sollte sie das gleiche Eingabeformat wie der Reduce-Task haben und die Ausgabe der Kombinierfunktion sollte ebenfalls mit der Eingabe des Reduce-Tasks übereinstimmen.
Wenn ein Entwickler eine Kombinierfunktion spezifiziert, wird diese bei jedem Schreiben des Puffers in das Dateisystem angewendet.

Die Aufgabe des Kombinierens kann auch innerhalb eines Map-Tasks durchgeführt werden.
Ein In-Map-Kombinierer unterscheidet sich von einem herkömmlichen Kombinierer, da die Map-Funktion eine lokale Aggregation durchführt, bevor sie die Daten ausgibt und in den Puffer schreibt.

### Einschränkungen von Hadoop v1
Apache Hadoop ist eine der beliebtesten Plattformen für die Speicherung und Verarbeitung großer Datenmengen und wird weltweit erfolgreich eingesetzt.
Obwohl Hadoop als skalierbare, zuverlässige, effiziente und kostengünstige Lösung gilt, wird es ständig weiterentwickelt.

Das Fehlen eines dedizierten Ressourcen-Schedulers erwies sich jedoch als eine der größten Einschränkungen von Hadoop v1.
Insgesamt gab es für Hadoop v1 einige Einschränkungen:

- Skalierbarkeit: Bei großen Hadoop-Clustern zeigten sich einige ernsthafte Einschränkungen bei der Skalierbarkeit.
  Dies liegt vor allem daran, dass es nur einen Job-Tracker pro Map-Reduce Cluster gibt, der sich sowohl um das Job-Scheduling, als auch um die Überwachung des Aufgabenfortschritts kümmert.
  Bei großen Clustern und einer hohen Anzahl von Jobs, ist dieser eine Job-Tracker nicht mehr in der Lage, die Ressourcen so schnell zu planen, wie sie benötigt werden.
- Der Bedarf an Nicht-MapReduce-Workloads: Hadoop v1 wurde nur für die Ausführung von MapReduce Aufträgen entwickelt.
  Das ist zwar für viele Anwendungen nützlich, allerdings nicht geeignet für andere Anwendungen wie Graphenverarbeitung und iterative Aufgaben.
  Es erforderte daher separate Cluster für MapReduce und andere Arten von Anwendungen.
  Die Aufgabenplanung in Hadoop v1 ist nicht für die Bewältigung heterogener Arbeitslasten optimiert.
- Cluster-Auslastung: Hadoop MapReduce ist auch durch seine unterschiedlichen Slots für Map- und Reduce-Aufgaben eingeschränkt.
  Dies liegt daran, dass die Slave-Knoten jeweils unterschiedliche Map- und Reduce-Aufgaben zugeordnet bekommen.
  Da diese Zuordnung statisch ist, kann ein Knoten, dem eine Reduce-Aufgabe zugewiesen wurde, keine Map-Aufgabe ausführen, auch wenn gerade keine Reduce-Aufgabe läuft.
  Dies schränkt die Auslastung des Clusters ein.


:::{figure} Bilder/Hadoop2.png
:figclass: margin
:label: fig:hadoop2

Aufbau von Hadoop v2
:::

Die oben genannten Einschränkungen waren die Motivation für Hadoop v2.
Abbildung {ref}`fig:hadoop2` zeigt das Schichtenmodell des Hadoop 2 Ökosystems.
Zwei charakteristische Merkmale in Hadoop 2 sind die Einführung von YARN, um die Ressourcenplanung von MapReduce zu entkoppeln und die Einführung von Spark.
Auf beide Komponenten werden wir im Folgenden genauer eingehen.

## YARN
Um die Grenzen von Hadoop 1 zu überwinden, wurde YARN (*Yet Another Resource Negotiator*) entwickelt.
Der Hauptzweck von YARN besteht darin, den Prozess der Ressourcenüberwachung und -planung vom MapReduce-Framework zu entkoppeln.
YARN teilt die Ressourcenverwaltung und die Auftragsplanung/-überwachung in separate Dienste auf.
Wie der Job-Tracker kümmert sich YARN nicht um den Datenfluss der Anwendung, sondern verwaltet nur Ressourcen.

Mit dieser Architektur bietet YARN einen Rahmen für die Verwaltung sowohl von MapReduce- und Nicht-MapReduce-Aufgaben.
Es ermöglicht die gleichzeitige Ausführung verschiedener Anwendungen in einem Cluster (z.B.
MapReduce und Streaming-Anwendungen).
YARN verbessert auch die Effizienz des Hadoop-Frameworks und ermöglicht eine bessere gemeinsame Nutzung von Ressourcen.


Im Folgenden werden die YARN Hauptkomponenten und deren Subkomponenten im Detail beschrieben.

**Container:**
Wir beginnen mit einem Container, da dieser die Grundlage der Ressourcenaufteilung in einem YARN System darstellt.
Sie sollten hier Container nicht mit einem Container verwechseln, wie Sie ihn vielleicht aus der Virtualisierung mit Docker oder ähnlichen kennen, auch wenn es an einigen Stellen Parallelen gibt.
Im Verständnis von YARN stellt ein Containter etwas anderes dar, nämlich eine *Einheit von Zuweisungsressourcen* auf einem einzelnen Knoten, in dem z.B. ein Anwendungsmaster oder anwendungsspezifische Aufgaben ausgeführt werden kann (z.B.
Map- oder Reduce-Tasks bei MapReduce), wie sie in den folgenden Abschnitten genauer vorgestellt werden.
Es kann mehrere Container auf einem einzelnen Knoten in einem bestimmten Cluster geben.
Die Verwendung wird vom Ressourcenmanager geplant und überwacht.


:::{figure} Bilder/YARN.png
:label: fig:YARN

Funktionsweise von YARN
:::

**Ressourcenmanager:**
Dieser Dienst ist pro Cluster einmal vorhanden.
Er dient der Überwachung des Zustands aller Knoten im Cluster und weist den Anwendungen Ressourcen zu.
Es gibt drei Kernkomponenten des Ressourcenmanagers (*Resource Manager*):

- Der **Anwendungsmanager** (*Application Manager*) ist verantwortlich für die Verwaltung der Anwendungen, welche die Nutzer und Nutzerinnen (Klienten) übermitteln.
  Er wird als Dienst innerhalb des Ressourcenmanagers ausgeführt.
  Er bietet die folgenden Hauptdienste an:
  - Annahme von Anfragen und Aufträgen von Klienten und Annahme aller anwendungsbezogenen Anfragen der Klienten.
  - Validieren der Anwendungsspezifikationen und Bereitstellung der Ressourcen für die Ausführung des Anwendungsmasters (siehe unten mehr zum Anwendungsmaster).
  - Neustart des Anwendungsmasters im Falle eines Fehlers.
  - Überwachung des Anwendungsfortschritts und Protokollierung der Laufzeitinformationen der Anwendungen
- Der **Scheduler** ist für die Aushandlung und  Zuweisung von Ressourcen an die Anwendungen, gemäß der Anforderung des Anwendungsmasters, verantwortlich.
  YARN umfasst die folgenden Scheduling-Algorithmen:
  - Der FIFO-Scheduler (First In First Out): Er bedient Anwendungsanfragen nach dem Prinzip *"Wer zuerst kommt, malt zuerst"*.
    Das heißt, jede neue Anfrage muss warten, bis der vorherige Auftrag abgeschlossen ist.
  - Der Kapazitäts-Scheduler: Eine Alternative zum FIFO-Scheduler, der zum Teil eine sehr lange Wartezeit hat, ist der Kapazitäts-Scheduler.
    Er teilt die Ressourcen des gesamten Clusters in verschiedene Warteschlangen (Gruppen) auf.
    Jede Warteschlange wird mit einem vorher festgelegten Bruchteil der Gesamtkapazität des Clusters belegt.
    Diese Zuweisung garantiert eine Mindestmenge an Ressourcen für jede Warteschlange.
    Der Hauptvorteil besteht also darin, dass Aufträge einer bestimmten Kategorie nun beendet werden können, ohne durch große oder niedrig priorisierte Aufträge einer anderen Kategorie aufgehalten zu werden.
  - Der faire Scheduler: Er weist die Ressourcen so zu, dass alle laufenden Anwendungen den gleichen Anteil an den im Cluster verfügbaren Ressourcen erhalten. Ähnlich wie beim Kapazitäts-Scheduler gehört jede Anwendung zu einer bestimmten Warteschlange, aber im Gegensatz zum Kapazitäts-Scheduler machen alle Jobs Fortschritte und werden nicht nach dem FIFO-Prinzip in ihre jeweiligen Warteschlangen eingereiht.
    Dieser Scheduler eignet sich am besten für unbekannte, unterschiedliche Arbeitslasten.
- Die **Sicherheitskomponente** ist für die Verwaltung des Zugriffs zwischen Anwendung und Container zuständig.
  Sie vergibt Token für die Anwendung und Token für den Container.

**Anwendungsmaster:**
Der Anwendungsmaster (*Application Master*) ist verantwortlich für das Lebenszyklusmanagement jeder Anwendung.
Er wird vom Ressourcenmanager für jeden von Klienten eingereichten Anwendungstyp gestartet und koordiniert die Ausführung einer Anwendung im Cluster.
Jede Anwendung hat ihren eigenen Anwendungsmaster, der die Aufgabe hat, im Namen der Anwendung selbst geeignete Ressourcencontainer vom Ressourcenmanager auszuhandeln und mit dem/den Knotenmanager(n) zusammenzuarbeiten, um Aufgaben auszuführen und zu überwachen.

**Knotenmanager:**
Der Knotenmanager existiert einmal pro Knoten und ist ein Worker-Daemon, der auf jedem Worker-Knoten im Cluster läuft.
Er ist für die Verwaltung des Lebenszyklus eines Containers verantwortlich, d.h. für das Starten, Überwachen und Steuern von Anwendungscontainern, die ihm vom Ressourcenmanager zugewiesen wurden, sowie für die Überwachung ihrer Ressourcennutzung.
Der Knotenmanager meldet sich beim Start beim Ressourcenmanager an und sendet Informationen über die auf den Knoten verfügbaren Ressourcen.
Jeder Knotenmanager sendet außerdem in regelmäßigen Abständen Informationen über seine Lebendigkeit an den Ressourcenmanager.

Abbildung {ref}`fig:YARN` fasst noch einmal die Funktionsweise von YARN und seinen Komponenten zusammen.
Der Ressourcenmanager ist verantwortlich für die Überwachung des Zustands aller Knoten in einem Cluster.
Jeder Arbeitsknoten hat einen Knotenmanager, der die lokalen Ressourcen des Knotens überwacht und den Ressourcenmanager aktualisiert.
Diese Informationen werden als *Knotenstatus* kommuniziert.

In der Abbildung sind außerdem zwei Klienten dargestellt.
Beide übermitteln ihre Aufträge an den Ressourcenmanager, der jeder Anwendung jeweils einen Anwendungsmaster zuweist.
Der Anwendungsmaster kommuniziert mit dem Ressourcenmanager und bezieht Ressourcen auf der Grundlage des Zustands der Knoten und dem Bedarf seiner Anwendung.
Ist ein Auftrag zum Beispiel ein MapReduce-Auftrag, werden diese Map- oder Reduce-Tasks in Containern gestartet, um Sandboxing zu gewährleisten.
Die Container geben den Status der MapReduce-Tasks an den Anwendungsmaster weiter.

### Hadoop 3
Seit der Einführung von YARN in Hadoop 2 ist Hadoop weiter gewachsen.
Hadoop 3 (veröffentlicht 2017) brachte einige wichtige Neuerungen mit sich, von denen zwei besonders hervorzuheben sind:

- **HDFS Erasure Coding**: Anstatt jeden Block dreifach zu replizieren, kann HDFS nun Löschcodes (*Erasure Codes*) verwenden, um Fehlertoleranz zu gewährleisten.
  Bei der Standardkonfiguration (Reed-Solomon RS-6-3) werden die Daten in sechs Blöcke aufgeteilt und drei Paritätsblöcke berechnet.
  Der Cluster kann damit den Ausfall von bis zu drei beliebigen Knoten tolerieren, benötigt aber nur noch 50 % zusätzlichen Speicherplatz – statt 200 % bei dreifacher Replikation.
  Erasure Coding eignet sich dabei besonders für kalte Daten, auf die selten zugegriffen wird, während für häufig abgerufene, heiße Daten die klassische Replikation weiterhin die bessere Wahl ist.
- **Unterstützung für mehrere Namenknoten**: In Hadoop 1 und 2 war der einzelne Namensknoten der *Single Point of Failure* des gesamten Systems.
  Hadoop 3 unterstützt nun mehr als zwei Namensknoten in einer Hochverfügbarkeitskonfiguration, was die Ausfallsicherheit des Clusters weiter erhöht.

## Spark
Während das Datenfluss-Programmiermodell, wie es unter anderem in MapReduce verwendet wird, für eine große Klasse von Anwendungen nützlich ist, gibt es Anwendungen, die nicht effizient als azyklische Datenflüsse ausgedrückt werden können.
Dies sind in der Regel Anwendungen, die Daten über mehrere parallele Operationen *wiederverwenden*.
Dazu gehören insbesondere zwei Anwendungsfälle, bei denen sich MapReduce als wenig performant gezeigt hat:

- Iterative Jobs: Viele gängige Algorithmen für maschinelles Lernen wenden eine Funktion wiederholt auf denselben Datensatz an, um einen Parameter zu optimieren (z.
  B.
  durch Gradientenabstieg).
  Während jede Iteration als MapReduce-Job ausgedrückt werden kann, muss jeder Job die Daten von der Festplatte neu laden, was zu einem erheblichen Leistungsverlust führt.
- Streaming basierte, interaktive Analysen: Bei der interaktiven Analyse von Daten  wollen Benutzerinnen und Benutzer einen Datensatz auf mehreren Rechnern in den Speicher laden und wiederholt abfragen.
  Bei MapReduce führt jedoch jede Abfrage zu erheblichen Latenzen (mehrere zehn Sekunden), da sie als separater MapReduce-Auftrag ausgeführt wird und jedesmal die Daten erneut von der Festplatte liest.

Um auch solche Anwendungen effizient zu bearbeiten, wurde ein weiteres Programmiermodell namens *Spark* entwickelt, das Anwendungen mit beständigen Datensätzen unterstützt und gleichzeitig ähnliche Skalierbarkeits- und Fehlertoleranzeigenschaften wie MapReduce bietet.

### Aufbau von Spark-Anwendungen
Spark-Anwendungen bestehen aus einem Treiberprozess und einer Reihe von Ausführungsprozessen (*Executor*).
Der Treiberprozess führt eine vorher definierte `main()`-Funktion aus, befindet sich auf einem Knoten im Cluster und ist für drei Dinge verantwortlich: das Verwalten von Informationen über die Spark-Anwendung, das Reagieren auf ein Benutzerprogramm oder eine Benutzereingabe und das Analysieren, Verteilen und Planen der Arbeit auf die Ausführungsprozesse.


:::{figure} Bilder/SparkArk.png
:figclass: margin
:label: fig:sparkarch

Architektur einer Spark-Anwendung
:::

Der Treiberprozess ist absolut unerlässlich, er ist das Herzstück einer Spark-Anwendung und verwaltet alle relevanten Informationen während der Lebensdauer der Anwendung.

Die Ausführungsprozesse sind für die tatsächliche Ausführung der Arbeit verantwortlich, die der Treiberprozess ihnen zuweist.
In Abbildung {ref}`fig:sparkarch` sehen wir links den Treiber und rechts vier Ausführungsprozesse.
In diesem Diagramm zeigen wir nicht, wie diese Prozesse auf die Knoten eines Clusters verteilt werden.
Der Benutzer kann durch Konfigurationen festlegen, wie viele Ausführungsprozesse auf jedem Knoten laufen sollen.

Daneben gibt es noch den *Clustermanager*.
Der Spark-Treiber und die Ausführungsprozesse existieren nicht im luftleeren Raum.
Der Clustermanager ist für die Verwaltung eines Clusters von Maschinen verantwortlich, auf denen die Spark-Anwendungen ausgeführt werden.
Etwas verwirrend ist, dass ein Clustermanager seine eigenen *Treiber* (manchmal auch Master genannt) und *Worker*-Abstraktionen hat.
Der Hauptunterschied besteht darin, dass diese an physische Maschinen und nicht an Prozesse (wie in Spark) gebunden sind.

Wenn es an der Zeit ist, eine Spark-Anwendung auszuführen, werden die Ressourcen vom Clustermanager angefordert, um sie auszuführen.
Je nachdem, wie unsere Anwendung konfiguriert ist, kann dies eine Ressource sein, auf welcher der Spark-Treiberprozess ausgeführt wird, oder es kann sich um Ressourcen für die Ausführungsprozesse handeln.
Im Laufe der Ausführung der Spark-Anwendung ist der Clustermanager für die Verwaltung der zugrunde liegenden Rechner verantwortlich, auf denen eine Anwendung ausgeführt wird.

Spark unterstützt derzeit drei Clustermanager: einen einfachen integrierten eigenständigen Clustermanager (*Standalone*), Hadoop YARN (das wir bereits kennengelernt haben) sowie *Kubernetes*.
Ältere Spark-Versionen unterstützten auch Apache Mesos, dessen Unterstützung jedoch seit Spark 3.2 (2021) eingestellt wurde.

### Ausführungsmodi

:::{figure} Bilder/SparkModi.png
:figclass: margin
:label: fig:sparkmodi

Spark Ausführungsmodi
:::

Ein Ausführungsmodus ermöglicht es zu bestimmen, wo sich die oben genannten Ressourcen physisch befinden.
Es gibt in Spark drei Modi zur Auswahl:

**Der Clustermodus** ist wahrscheinlich die häufigste Art, Spark-Anwendungen auszuführen.
Im Clustermodus übergibt ein Benutzer ein kompiliertes Skript an einen Clustermanager.
Der Clustermanager startet dann den Treiberprozess auf einem Arbeitsknoten innerhalb des Clusters, zusätzlich zu den Ausführungs-Prozessen.
Dies bedeutet, dass der Clustermanager für die Verwaltung aller mit Spark-Anwendungen verbundenen Prozesse verantwortlich ist.
Abbildung {ref}`fig:sparkmodi` zeigt, dass der Clustermanager den Treiber auf einem Arbeitsknoten und die Ausführungsknoten auf anderen Arbeitsknoten platziert hat.

**Der Client-Modus** ist nahezu identisch mit dem Cluster-Modus, mit dem Unterschied, dass der Spark-Treiberprozess auf dem Client-Rechner verbleibt, der die Anwendung übermittelt hat.
Das bedeutet, dass der Client Rechner für die Verwaltung des Spark-Treiberprozesses verantwortlich ist und der Clustermanager die Ausführungs-Prozesse verwaltet.
In Abbildung {ref}`fig:sparkmodi` wird die Spark-Anwendung auf einem Rechner ausgeführt, der sich nicht im Cluster befindet.
Solche Rechner werden im Allgemeinen als Gateway-Rechner oder Edge-Knoten bezeichnet.

**Der lokale Modus** unterscheidet sich deutlich von den beiden vorherigen Modi: Er führt die gesamte Spark-Anwendung auf einem einzigen Rechner aus.
Die Parallelität wird durch Threads auf diesem einzelnen Rechner erreicht.
Dies ist eine gängige Methode, um Spark zu erlernen, Anwendungen zu testen oder iterativ mit der lokalen Entwicklung zu experimentieren.
Wir empfehlen jedoch nicht den lokalen Modus für die Ausführung von Produktionsanwendungen zu verwenden.

### Programmiersprachen
Auf den Ausführungsprozessen wird in den meisten Fällen immer Spark-Code ausgeführt.
Der Treiber kann jedoch über verschiedene Sprach-APIs von Spark aus einer Reihe verschiedener Sprachen *gesteuert* werden.

In den meisten Fällen stellt Spark einige *Kernkonzepte* in jeder Sprache vor; diese Konzepte werden dann in Spark-Code übersetzt, der auf dem Cluster von Maschinen ausgeführt wird.
Wenn Sie nur die strukturierten APIs verwenden, auf die wir im nächsten Kapitel eingehen werden, können Sie davon ausgehen, dass alle Sprachen ähnliche Leistungsmerkmale aufweisen.
Folgende Sprachen werden häufig mit Spark verwendet:
- **Scala:**
  Spark ist hauptsächlich in Scala geschrieben und damit ist Scala die *Standardsprache* von Spark.
- **Java:**
  Obwohl Spark in Scala geschrieben ist, haben die Autoren von Spark darauf geachtet, dass sie Spark-Code in Java schreiben können.
- **Python:**
  Python unterstützt fast alle Konstrukte, die auch Scala unterstützt.
- **SQL**:
  Spark unterstützt eine Teilmenge des ANSI SQL 2003-Standards.
  Dies macht es für Analysten und Nicht-Programmierer und Programmiererinnen leichter, die Vorteile der Big-Data-Funktionen von Spark zu nutzen.
- **R**:
  Spark verfügt über zwei häufig verwendete R-Bibliotheken: eine als Teil des Spark-Kerns (*SparkR*) und eine weitere als ein von der R-Community entwickeltes Paket (*sparklyr*).

Jede Sprach-API behält dieselben Kernkonzepte bei.
Wenn Sie Spark von Python oder R aus verwenden, schreiben Sie keine expliziten JVM-Anweisungen.
Stattdessen schreiben Sie Python- und R-Code, den Spark in Code übersetzt, den es dann auf den JVMs ausführen kann.

### Das Spark-Ökosystem
Ähnlich wie Hadoop besteht Spark aus mehreren Komponenten, die auf einem gemeinsamen Kern aufbauen.
Abbildung {ref}`fig:sparkarch` zeigt bereits die Grundarchitektur; darüber hinaus bietet Spark folgende Bibliotheken:

- **Spark SQL und DataFrames**: Die am häufigsten genutzte Komponente.
  Sie erlaubt es, strukturierte Daten über eine SQL-Schnittstelle oder über die DataFrame-API abzufragen und zu verarbeiten.
  Im nächsten Kapitel werden wir uns damit genauer beschäftigen.
- **Structured Streaming**: Ermöglicht die kontinuierliche Verarbeitung von Datenströmen (*Streaming*) mit derselben DataFrame/SQL-API wie bei Batch-Verarbeitung.
  Intern wird ein Datenstrom als eine unendlich wachsende Tabelle behandelt, sodass Entwicklerinnen und Entwickler nicht zwischen Batch- und Streaming-Code unterscheiden müssen.
- **MLlib**: Eine Bibliothek für maschinelles Lernen, die gängige Algorithmen (Klassifikation, Regression, Clustering, kollaboratives Filtern) sowie Hilfswerkzeuge für Feature-Engineering und Modell-Pipelines enthält.
  MLlib nutzt die verteilte Recheninfrastruktur von Spark, sodass Modelle auch auf sehr großen Datensätzen trainiert werden können.
- **GraphX**: Eine Bibliothek zur Graphverarbeitung, mit der Algorithmen auf großen Graphstrukturen (z.B. soziale Netzwerke, Webgraphen) parallelisiert ausgeführt werden können.

Eine vollständige Behandlung aller dieser Komponenten würde den Rahmen dieses Kurses sprengen.
Im folgenden Kapitel werden wir uns auf Spark SQL und DataFrames konzentrieren, da diese die praktisch wichtigste Schnittstelle für die Datenverarbeitung darstellen.

### Resiliente, verteilte Datensätze
Die Hauptabstraktion in Spark ist die eines *resilienten verteilten* Datensatzes (*Resilient Distributed Dataset, RDD*), der eine Sammlung von Objekten darstellt, welche nur gelesen werden können.
Diese Objekte sind über eine Reihe von Rechnern partitioniert und können wiederhergestellt werden, wenn eine Partition verloren geht.
Dies geschieht zum Beispiel dadurch, dass Spark sich merkt, wie der Datensatz erzeugt wurde.

Benutzer können ein RDD explizit im Speicher zwischenlagern und in mehreren MapReduce-ähnlichen parallelen Operationen wiederverwenden.
RDDs erreichen dabei Fehlertoleranz durch den Begriff der Abstammung (*Lineage*): Wenn eine Partition eines RDDs verloren geht, verfügt das RDD über genügend Informationen darüber, wie es von anderen RDDs abgeleitet wurde, um genau diese Partition wiederherstellen zu können

Die Elemente eines RDD müssen nicht im physischen Speicher vorhanden sein; stattdessen enthält ein Handle auf ein RDD genügend Informationen, um das RDD, ausgehend von den Daten in einem dauerhaften Speicher, zu berechnen.
Das bedeutet, dass RDDs immer rekonstruiert werden können, auch wenn Knoten ausfallen.

Intern ist jedes RDD durch fünf Eigenschaften gekennzeichnet:
- Eine Funktion, mit der die Aufteilung und die einzelnen Teile/Partitionen berechnet werden können.
- Eine Liste von Abhängigkeiten von anderen RDDs
- Optional ein Partitionierer für Schlüssel-Wert-RDDs  (z.B.
  um zu speichern, dass das RDD hash-partitioniert ist)
- Optional eine Liste der bevorzugten Speicherorte, an denen jede Aufteilung berechnet werden soll (z.B.
  Block Speicherorte für eine Hadoop Distributed File System [HDFS]-Datei)
- Eine Liste mit Partitionen

Diese Eigenschaften bestimmen alle Möglichkeiten von Spark zur Planung und Ausführung eines Benutzerprogramms, welches auf diesen RDDs arbeitet.

Während in der ersten Version von Spark RDDs noch die Haupt-Schnittstelle waren, werden sie heute nur noch selten direkt genutzt, stattdessen setzt man eher auf *DataSets* oder *DataFrames*, auf die wir im nächsten Kapitel noch genauer eingehen werden.
In der Praxis werden diese am Ende jedoch auch auf RDDs abgebildet.

Mit RDDs hat man die volle Kontrolle über die Daten, denn jeder Datensatz in einem RDD ist einfach ein Java- oder Python-Objekt.
Man kann in solchen Objekten alles in jedem beliebigen Format speichern.
Das verleiht RDDs eine große Macht, aber nicht ohne potenzielle Probleme.
Jede Manipulation und jede Interaktion zwischen Werten muss von Hand definiert werden, was bedeutet, dass man das Rad für jede Aufgabe neu erfinden muss.
Auch Optimierungen erfordern viel manuelle Arbeit, da Spark die innere Struktur Ihrer Datensätze nicht versteht, wie es bei den strukturierten APIs (wie z.B.
DataFrames) der Fall ist.

Beispielsweise speichern die strukturierten APIs von Spark Daten automatisch in einem optimierten, komprimierten Binärformat.
Um die gleiche Platzersparnis und Leistung mit RDDs zu erreichen, müsste man die gleiche Art von Format für die eigenen Objekte und alle Low-Level-Operationen zur Berechnung selbst implementieren.
Ebenso müssen Optimierungen wie Umordnungsfilter und Aggregationen, die in Spark SQL automatisch erfolgen, von Hand implementiert werden.
Deshalb werden RDDs nur noch selten direkt genutzt.
Wir werden daher in diesem Kurs auch im nächsten Kapitel im Schwerpunkt DataFrames behandeln, da sich auch mit diesen die wichtigen Prinzipien von Spark und der Umgang mit verteilten Daten, einfacher verdeutlichen lassen.


:::{admonition} Zusammenfassung
In diesem Kapitel haben wir uns mit den Grundlagen von Big Data und den wichtigsten Frameworks zu deren Verarbeitung beschäftigt:
- **Big Data** wird durch die fünf V's charakterisiert: Volumen, Schnelligkeit, Vielfältigkeit, Wahrhaftigkeit und Wert.
  Im Gegensatz zu HPC-Systemen stehen bei Big-Data-Systemen Fehlertoleranz, Skalierbarkeit und Verfügbarkeit im Vordergrund.
- Das **CAP-Theorem** besagt, dass verteilte Systeme im Fehlerfall nicht gleichzeitig Konsistenz und Verfügbarkeit garantieren können.
  Big-Data-Systeme setzen häufig auf BASE-Eigenschaften statt auf strikte ACID-Garantien.
- **MapReduce** ist ein Programmiermodell, das große Datenmengen durch zwei Funktionen – Map und Reduce – verarbeitet.
  Die Parallelisierung erfolgt automatisch durch das Laufzeitsystem; der Schlüsselmechanismus ist die Shuffle-Phase, die Zwischenergebnisse nach Schlüsseln gruppiert.
- **Hadoop** ist die bekannteste Open-Source-Implementierung von MapReduce.
  Es basiert auf HDFS für die verteilte Datenspeicherung (mit dreifacher Replikation und 128 MB Blockgröße) und einem Job-Tracker/Task-Tracker-Modell für die Aufgabenverteilung.
- **YARN** wurde in Hadoop v2 eingeführt, um die Ressourcenverwaltung von der Aufgabenplanung zu entkoppeln und auch Nicht-MapReduce-Workloads zu unterstützen.
- **Spark** erweitert das MapReduce-Paradigma um In-Memory-Verarbeitung und unterstützt iterative sowie interaktive Workloads effizienter.
  Kernkonzepte sind RDDs (resiliente, verteilte Datensätze), enge und breite Transformationen sowie Lazy Evaluation, bei der die eigentliche Ausführung erst durch eine Aktion ausgelöst wird.
:::

## Lösungen der Selbsttestaufgaben

:::{dropdown} Lösung Selbsttestaufgabe 1
In der MapPhase ist der Schlüssel die Liste der Webseiten, der Eingabewert die Liste der ausgehenden Links.
Die Ausgabe-Werte sind die ausgehenden Links und die Anzahl ihrer Vorkommen:

  ```{code-block} python
  :caption: Map-Phase
  map(String key, iterator websites):
      for each element e in websites:
          EmitIntermediate(e, 1)
  ```


In der Reduce-Phase werden nun die Webseiten zusammengefasst.

  ```{code-block} python
  :caption: Reduce-Phase
  reduce(String key, iterator websites):
      result = 0
      for each element e in websites:
          result += e
      Emit(result)
  ```
:::


:::{dropdown} Lösung Selbsttestaufgabe 2
Die Anzahl der Blöcke lässt sich einfach mit der Größe der Datei durch die Blockgröße berechnen, das Ergebnis muss dann aufgerundet werden.
Der Speicherbedarf ergibt sich dann aus der Anzahl der Blöcke, multipliziert mit der Blockgröße, multipliziert mit der Anzahl der Kopien.

Insgesamt also:


| Anzahl Kopien | Größe der Blöcke | Dateigröße | Anzahl Blöcke | Speicherbedarf |
| --- | --- | --- | --- | --- |
| 2 | 64 MB | 424 MB | 7 | 896 MB |
| 2 | 128 MB | 424 MB | 4 | 1024 MB |
| 2 | 256 MB | 424 MB | 2 | 1024 MB |
| 3 | 64 MB | 424 MB | 7 | 1344 MB |
| 3 | 128 MB | 424 MB | 4 | 1536 MB |
| 3 | 256 MB | 424 MB | 2 | 1536 MB |
| 2 | 64 MB | 1451 MB | 23 | 2944 MB |
| 2 | 128 MB | 1451 MB | 12 | 3072 MB |
| 2 | 256 MB | 1451 MB | 6 | 3072 MB |
| 3 | 64 MB | 1451 MB | 23 | 4416 MB |
| 3 | 128 MB | 1451 MB | 12 | 4608 MB |
| 3 | 256 MB | 1451 MB | 6 | 4608 MB |
| 2 | 64 MB | 351 MB | 6 | 768 MB |
| 2 | 128 MB | 351 MB | 3 | 768 MB |
| 2 | 256 MB | 351 MB | 2 | 1024 MB |
| 3 | 64 MB | 351 MB | 6 | 1152 MB |
| 3 | 128 MB | 351 MB | 3 | 1152 MB |
| 3 | 256 MB | 351 MB | 2 | 1536 MB |
:::