# Datenverarbeitung mit Spark

Nachdem wir im letzten Kapitel dieses Kurses einige Begriffe aus dem Bereich BigData kennengelernt haben und nun die Begriffe MapReduce, Hadoop und Spark hoffentlich etwas besser einordnen können, wollen wir in uns in diesem letzten Kapitel etwas tiefer mit Spark beschäftigen und auch einen Blick darauf werfen, wie Programme in Spark geschrieben - aber auch verarbeitet werden.

Wir werden die Beispiele hier sowohl in Scala, der Programmiersprache von Spark, durchgehen, als auch in Python.
Scala ist in vielen Punkten Java sehr ähnlich, die Verwendung von Python erlaubt uns jedoch die Verwendung von Notebooks.
Im Gegensatz zum High Performance Computing ist hier die Sprache auch nicht entscheidend.
Das Ziel bei Spark Anwendungen ist zwar auch insgesamt eine hohe Performance, aber ohne dabei *das letzte* aus der Hardware heraus zu bekommen, wie es beim HPC oft der Fall ist.

Hier kann nur eine kleine Einführung gegeben werden, da Spark, wie bereits erwähnt, sehr umfangreich ist.
Wir wollen zudem dabei auch kennenlernen, wie Spark einen Job umsetzt und auf verschiedene, parallele Rechnereinheiten verteilt und uns weniger mit der Programmierung beschäftigen, da dies stark in den Bereich der Datenverarbeitung mit SQL geht, der nicht Teil dieses Kurses ist.

Es gibt verschiedene Arten, Spark zu nutzen.
Wir wollen hier zunächst den *interaktiven* Modus vorstellen.
Wenn man diesen verwendet, kann man direkt Befehle an Spark senden.
Eine andere Möglichkeit ist die Verwendung des *Batch-Modus*, bei dem vollständige Jobs an Spark geschickt werden, welche der Cluster dann abarbeitet.
Der interaktive Modus eignet sich gut, um die Funktionsweise von Spark zu erlernen, während der Batch-Modus eher in einer Produktionsumgebung verwendet wird.


:::{admonition} Lernziele
Nach dem Durcharbeiten dieses Kapitels sollten Sie in der Lage sein:
- eine Spark-Session zu starten und im interaktiven Modus einfache DataFrames zu erstellen und zu manipulieren.
- den Unterschied zwischen Transformationen und Aktionen zu erklären sowie die Konzepte enger und breiter Transformationen zu beschreiben.
- das Prinzip der Lazy Evaluation in Spark zu verstehen und zu erklären, warum es für die Optimierung wichtig ist.
- Spark-Jobs über `spark-submit` im Batch-Modus zu starten.
- den Unterschied zwischen DataFrames und DataSets zu erläutern und die Rolle des Catalyst-Optimierers zu beschreiben.
- die Phasen der Ausführung eines Spark-Jobs (logische Planung, physische Planung, Ausführung) zu beschreiben.
- zu erklären, wie Spark Jobs in Stufen (*Stages*) und Tasks aufgeteilt werden und welche Rolle Shuffles dabei spielen.
- Daten aus externen Quellen (z.B. CSV) in einen DataFrame zu laden und grundlegende Operationen wie `select`, `where` und `selectExpr` anzuwenden.
:::

## Ein Beispiel im interaktiven Modus
Wir wollen zunächst mit einem einfachen Beispiel beginnen, in dem Sie einige Grundbegriffe von Spark kennenlernen werden, auf die wir später genauer eingehen.

Zunächst einmal muss man Spark starten.
Dies kann man, wenn man Spark installiert hat, mit dem Befehl `spark-shell` und für Pyspark mit dem Befehl `pyspark` machen.

Wie im letzten Kapitels beschrieben, wird eine Spark-Anwendung über einen sogenannten Treiberprozess namens *SparkSession* gesteuert.
Es besteht eine Eins-zu-Eins-Entsprechung zwischen einer SparkSession und einer (interaktiven) Spark-Anwendung.
In Scala und Python ist diese Session als die Variable `spark` verfügbar, wenn Sie die Konsole mit einer interaktiven Session starten.
Wenn Sie das Kommando in der Konsole eingeben, bekommen Sie Informationen über ihre Session.
In Scala sollten Sie etwas wie in Quelltext {ref}`lst:sparkSessionScala` sehen, in Python wie in Quelltext {ref}`lst:sparkSessionPython`.


```{code-block} python
:label: lst:sparkSessionScala
:caption: Eine Spark-Session in Scala
res1: org.apache.spark.sql.SparkSession = org.apache.spark.sql.SparkSession@525b416f
```


```{code-block} python
:label: lst:sparkSessionPython
:caption: Eine Spark-Session in Python
<pyspark.sql.session.SparkSession object at 0x7fdb4eab2820>
```


Wir wollen nun unseren ersten richtigen Sparkbefehl ausführen und einen neuen DataFrame erstellen.
Dies ist in Quelltext {ref}`lst:sparkFrame` dargestellt.


```{code-block} python
:label: lst:sparkFrame
:caption: Einfacher DataFrame in Spark
// in Scala
val myRange = spark.range(1000).toDF("number")
# in Python
myRange = spark.range(1000).toDF("number")
```


Dieser Befehl erstellt einen DataFrame mit einer Spalte, welche $1000$ Zeilen mit Werten von $0$ bis $999$ enthält.
Dabei ist wichtig zu wissen, dass diese Zahlen auch direkt eine *verteilte* Sammlung darstellen.
Das heißt, wenn unsere Session auf einem Cluster ausgeführt wird, existieren die Teile dieses Zahlenbereichs auf unterschiedlichen Ausführungsprozessen und Knoten.

Ein DataFrame ist die gängigste *strukturiert*e API in Spark und stellt einfach eine Tabelle mit Zeilen und Spalten dar.
Die Liste, welche die Spalten und die Typen innerhalb dieser Spalten definiert, wird als *Schema* bezeichnet.
Sie können sich einen DataFrame wie eine Tabellenkalkulation mit benannten Spalten vorstellen, mit einem grundlegenden Unterschied: Eine Tabellenkalkulation befindet sich meist auf einem Computer an einem bestimmten Ort, während ein Spark DataFrame tausende von Computern umfassen kann.
In unserem Beispiel haben wir eine Tabelle mit einer Spalte.
Der *Name* dieser Spalte ist `number`.

Die Aufteilung der Daten in sogenannte Partitionen ist notwendig, damit die Ausführungsprozesse die Arbeit parallel ausführen können.
Eine Partition ist eine Sammlung von Zeilen des DataFrames, die sich auf einer physischen Maschine in einem Cluster befinden.
Die Partitionen eines DataFrame stellen dar, wie die Daten während der Ausführung physisch über den Rechnercluster verteilt werden.
Wenn man nur eine Partition hat, hat Spark nur eine Parallelität von eins (also keine), auch wenn Sie Tausende von Ausführungsprozessen haben.
Wenn Sie viele Partitionen, aber nur einen Ausführungsprozess haben, hat Spark immer noch eine Parallelität von eins, da es nur eine Berechnungsressource gibt.

Ein wichtiger Punkt ist, dass Sie mit DataFrames Partitionen (größtenteils) nicht manuell oder individuell manipulieren.
Sie legen lediglich High-Level-Transformationen von Daten in den physischen Partitionen fest, und Spark bestimmt, wie diese Arbeit tatsächlich auf dem Cluster ausgeführt wird.

### Transformationen

:::{figure} Bilder/narrowTrans.png
:figclass: margin
:label: Fig:NarrowTrans

Enge Transformation
:::


:::{figure} Bilder/wideTrans.png
:figclass: margin
:label: Fig:wideTrans

Breite Transformation
:::


In Spark sind die Kerndatenstrukturen unveränderlich, d.h. sie können nach ihrer Erstellung nicht mehr geändert werden.
Dies mag auf den ersten Blick wie ein seltsames Konzept erscheinen: Wenn man sie nicht ändern kann, wie soll man sie dann verwenden?
Um einen DataFrame zu *ändern*, müssen Sie Spark mitteilen, wie Sie ihn ändern möchten.
Diese Anweisungen werden als Transformationen bezeichnet.
Lassen Sie uns eine einfache Transformation durchführen, um alle geraden Zahlen in unserem aktuellen DataFrame zu finden.
Dies ist in Quelltext {ref}`lst:sparkTrans` dargestellt.


```{code-block} python
:label: lst:sparkTrans
:caption: Transformation in Spark
// in Scala
val divisBy2 = myRange.where("number % 2 = 0")
# in Python
divisBy2 = myRange.where("number % 2 = 0")
```

Diese Transformation gibt zunächst einmal keine Ausgabe zurück.
Das liegt daran, dass wir nur eine abstrakte Transformation angegeben haben und Spark erst dann auf Transformationen reagiert, wenn wir eine Aktion aufrufen (auf Aktionen kommen wir gleich zu sprechen).
Transformationen sind der Kern dessen, was man in Spark ausdrücken kann.
Es gibt zwei Arten von Transformationen: solche, die *enge Abhängigkeiten* haben, und solche, die *breite Abhängigkeiten* haben.

Transformationen, die aus engen Abhängigkeiten bestehen (enge Transformation, *narrow transformation*), sind solche, bei denen jeweils *eine* Eingabepartition zu nur *einer* Ausgabepartition beiträgt.
Im vorangegangenen Codeschnipsel spezifiziert die `where`-Anweisung eine solche enge Abhängigkeit, da jede Partition nur sich selbst kennen muss, um die geraden Zahlen zu finden.
Praktisch können Sie sich das so vorstellen: Um zu bestimmen, ob die Zahlen in einer Partition gerade sind, ist es nicht notwendig, sich die anderen Partitionen anzusehen.

Bei einer Transformation im Stil einer breiten Abhängigkeit (oder breiten Transformation, *wide transformation*) trägt *eine* Eingabepartition zu *vielen* Ausgabepartitionen bei.
Dies wird oft auch als *Shuffle* bezeichnet, da Spark die Partitionen im gesamten Cluster austauscht.
Ein Beispiel hier wäre z.B.
eine Sortier-Operation, bei welcher das Ergebnis einer Partition von allen Partitionen anhängt (man braucht ja die Daten aller Partitionen, um diese ordnen zu können).


### Lazy evaluation
Lazy evaluation (träge Evaluierung) bedeutet, dass Spark bis zum letzten Moment wartet, um den Graphen der Berechnungsanweisungen auszuführen.
Anstatt die Daten sofort zu ändern, wenn Sie eine Operation ausführen, erstellt Spark also einen Plan mit Transformation, die Sie auf Ihre Daten anwenden möchten.
Wenn Sie mit der Ausführung des Codes bis zur letzten Minute warten, kompiliert Spark diesen Plan mit Transformationen zu einem physischen Plan, der so effizient wie möglich im Cluster ausgeführt wird.
Wie die Ausführung eines solchen Plans angestoßen wird, diskutieren wir im nächsten Abschnitt.

Dies bietet den Vorteil, dass Spark den gesamten Datenfluss von Anfang bis Ende optimieren kann.
### Aktionen
Transformationen ermöglichen es uns, unseren logischen Transformationsplan aufzubauen.
Um die Berechnung nun aber auszulösen, führen wir eine Aktion aus.
Eine Aktion weist Spark an, ein Ergebnis aus einer Reihe von Transformationen zu berechnen.
Die einfachste Aktion ist `count`, die uns die Gesamtzahl der Datensätze im DataFrame liefert.


```{code-block} python
:label: lst:sparkAtion
:caption: Aktion in Spark
divisBy2.count()
```


Natürlich ist `count ` nicht die einzige Aktion.
Es gibt drei Arten von Aktionen:
- Aktionen zur Anzeige von Daten in der Konsole (`show()`)
- Aktionen zum Sammeln von Daten in nativen Objekten in der jeweiligen Sprache(`collect()`)
- Aktionen zum Schreiben in Ausgabedateien


```{code-block} python
:label: lst:sparkshow
:caption: Der Show-Befehl
myRange.show() # Zeigt i.d.R. die ersten 20 Zeilen
divsBy2.show(5) # zeigt die ersten 5 Zeilen
```


Durch die Angabe einer Aktion starten wir einen Spark-Job, der eine Filtertransformation, eine Aggregation und eine Collect-Aktion durchführt.
In unserem Beispiel ist Filter eine enge Transformation und die Aggregation eine breite Transformation, welche die Zählungen pro Partition durchführt.
Collect überträgt das Ergebnis in ein natives Objekt der jeweiligen Sprache.

Hinweis: Sie können sich mit *show()* jederzeit einen Teil ihres DataFrames ausgeben lassen.
Dies kann, besonders im interaktiven Modus, helfen, zu verstehen, was ein Programm macht.
Sie sollten dabei jedoch beachten, dass jedes *show* eine Aktion ist, die dazu führt, dass die Evaluierung ihres bisherigen Plans nun tatsächlich beginnt.
Je weniger Transaktionen Spark bis dahin gesammelt hat, umso weniger Optimierungen kann es bei der Analyse des Planes durchführen.
Daher sollten Befehle wie *show()* in der Produktion tatsächlich nur dann verwendet werden, wenn die Daten benötigt werden.

### Batch-Jobs in Spark
Neben dem interaktiven Modus gibt es in Spark auch die Möglichkeit, Jobs im Batch-Modus zu starten.

Mit `spark-submit`, einem integrierten Befehlszeilentool, kann man so interaktive Erkundung leicht in Produktionsanwendungen umwandeln.
`spark-submit` hat nur eine Aufgabe: Anwendungscode  wird an einen Cluster gesendet und dort gestartet.
Nach dem Senden wird die Anwendung ausgeführt, bis sie beendet wird (die Aufgabe abgeschlossen ist) oder ein Fehler auftritt.
Das funktioniert mit allen von Spark unterstützten Clustermanagern, einschließlich Standalone, YARN und Kubernetes.

`spark-submit` bietet mehrere Steuerelemente, mit denen Sie die Ressourcen angeben können, die Ihre Anwendung benötigt, wie sie ausgeführt werden soll und welche Befehlszeilenargumente sie hat.

Sie können Anwendungen in jeder der von Spark unterstützten Sprachen schreiben und sie dann zur Ausführung übergeben.
Das einfachste Beispiel ist die Ausführung einer Anwendung auf Ihrem lokalen Rechner.
Wir zeigen dies, indem wir eine Scala-Beispielanwendung ausführen, die mit Spark geliefert wird.

Wenn wir eine Java- oder Scala-Applikation mit Spark starten wollen, brauchen wir hier ein kompiliertes Binary, in unserem Beispiel
`spark-examples_2.12-3.3.1.jar`


```{code-block} python
:label: lst:sparksubmit1
:caption: *spark-submit* mit Java/Scala
spark-submit \
    --class org.apache.spark.examples.SparkPi \
    --master local \
    /usr/local/spark/examples/jars/spark-examples_2.12-3.3.1.jar 10

# Pi is roughly 3.1407191407191406
```


Diese Beispielanwendung berechnet die Ziffern von $pi$ bis zu einem gewissen Grad der Schätzung.
Dazu wird die Monte-Carlo Methode verwendet, die Sie schon im letzten Kapitel kennengelernt haben.
Hier haben wir `spark-submit` zudem mitgeteilt, dass wir die Berechnung auf unserem lokalen Rechner ausführen wollen, welche Klasse und welches JAR wir ausführen möchten, sowie einige Befehlszeilenargumente für diese Klasse.

Wir können auch eine Python-Version der Anwendung mit dem folgenden Befehl ausführen:


```{code-block} python
:caption: *spark-submit* mit Python
spark-submit \
    --master local \
    /usr/local/spark/examples/src/main/python/pi.py 10

# Pi is roughly 3.145640
```


Der Python-Code ist in Quelltext {ref}`lst:pySparkexample` dargestellt.


```{code-block} python
:label: lst:pySparkexample
:caption: Berechnung von Pi mit PySpark (pi.py)
import sys
from random import random
from operator import add
from pyspark.sql import SparkSession

if __name__ == "__main__":
    """
    Usage: pi [partitions]
    """
    spark = SparkSession.builder.appName("PythonPi").getOrCreate()

    partitions = int(sys.argv[1]) if len(sys.argv) > 1 else 2
    n = 100000 * partitions

    def f(_: int) -> float:
        x = random() * 2 - 1
        y = random() * 2 - 1
        return 1 if x**2 + y**2 <= 1 else 0

    count = (
        spark.sparkContext.parallelize(range(1, n + 1), partitions).map(f).reduce(add)
    )
    print("Pi is roughly %f" % (4.0 * count / n))

    spark.stop()
```


In diesem Beispiel wird zunächst eine Sparksession erstellt.
Danach wird der Wert von `partitions` von der Eingabe des Programms gelesen.
Die Funktion f sollten Sie schon aus der Kurseinheit 5 kennen.
Hier wird bestimmt, ob ein zufälliger Punkt innerhalb oder außerhalb des Einheitskreises liegt.

Die eigentliche Parallelisierung passiert dann in der Zeile, in der `count` berechnet wird.
Mit `parallelize(range(1, n + 1), partitions)` wird ein RDD (Resilient Distributed Dataset) über die Zahlen von 1 bis n erzeugt.
Dieses RDD besteht dabei aus `partitions` Partitionen.

Danach wird auf dieses RDD mit `map(f)` die Funktion f als Map funktion aufgerufen.
Das bedeutet, dass für jeden Wert der Zahlen von $1$ bis $n$ die Funktion `f` aufgerufen wird, die für einen zufälligen Punkt bestimmt, ob er im Kreis liegt oder nicht.
Zum Abschluss wird mit `reduce` die Summe der Ergebnisse dieser Funktion berechnet.
Wir verwenden hier also das MapReduce-Schema, um $\pi$ zu berechnen.

## Strukturierte Datensammlungen in Spark

Nach diesem ersten Überblick über Spark wollen wir uns nun etwas mehr mit den am meisten verwendeten Datenstrukturen in Spark beschäftigen.
Gerade DataFrames wurden in den vorherigen Abschnitten bereits mehrfach erwähnt.

Spark hat zwei Arten von strukturierten Datensammlungen: *DataFrames* und *DataSets*.
Wir werden später auf die (nuancierten) Unterschiede eingehen, aber zunächst beide beschreiben und definieren.

DataFrames und DataSets sind (verteilte) tabellenartige Sammlungen von Daten mit genau definierten Zeilen und Spalten.
Jede Spalte muss die gleiche Anzahl von Zeilen haben.
Für fehlende Daten kann jedoch *null* verwendet werden.
Jede Spalte hat Typinformationen, die für jede Zeile konsistent sein müssen.
Für Spark stellen DataFrames und DataSets unveränderliche, langsam ausgewertete (*Lazy Evaluation*) Pläne dar, die angeben, welche Operationen auf Daten an einem Ort angewendet werden sollen, um eine bestimmte Ausgabe zu erzeugen.

Wenn wir eine Aktion auf einem DataFrame durchführen, weisen wir Spark an, diese Transformationen durchzuführen und das Ergebnis zurückzugeben.
Die Pläne stellen dar, wie Zeilen und Spalten zu manipulieren sind, um das vom Benutzer gewünschte Ergebnis zu erhalten.

Um diese Definitionen etwas zu präzisieren, müssen wir auch über *Schemata* sprechen, mit denen die Datentypen definiert werden, welche in einer verteilten Datensammlung definiert sind.

### Schemata
Ein Schema definiert die Spaltennamen und -typen eines DataFrames.
Man kann Schemata manuell definieren oder ein Schema aus einer Datenquelle einlesen.
Anders ausgedrückt beschreibt ein Schema die Spalteneigenschaften der Tabelle, als die man sich die DataFrames vorstellen kann.

### Überblick über die strukturierten Spark-Typen

Spark ist praktisch eine eigene Programmiersprache.
Intern verwendet Spark eine Engine namens *Catalyst*, die ihre eigenen Typinformationen für die Planung und Verarbeitung der Daten verwendet.
Dadurch wird eine Vielzahl von Ausführungsoptimierungen möglich.

Auch wenn wir die strukturierten APIs von Spark mit Sprachen wie Python oder R verwenden, werden für die meisten Manipulationen ausschließlich die Spark-Typen, und nicht etwa die Python-Typen verwendet.
Der Code in Listing {ref}`lst:sparkAdd` führt zum Beispiel keine Addition in Scala oder Python durch; er führt die Addition ausschließlich in Spark durch.


```{code-block} python
:label: lst:sparkAdd
:caption: Addition mit Spark
// in Scala
val df = spark.range(500).toDF("number")
df.select(df.col("number") + 10)
# in Python
df = spark.range(500).toDF("number")
df.select(df["number"] + 10)
```

Die Addition erfolgt, weil Spark einen in einer Eingabesprache geschriebenen Ausdruck in die interne Catalyst-Darstellung konvertiert (als gleichen oder ähnlichen Datentyp).

### DataFrames und  DataSets

Innerhalb der strukturierten APIs gibt es im Wesentlichen zwei weitere APIs: Die "untypisierten" DataFrames und die "typisierten" DataSets.
Zu sagen, dass DataFrames untypisiert sind, ist etwas ungenau; sie haben Typen, aber Spark verwaltet diese Datentypen vollständig und prüft nur zur *Laufzeit*, ob diese Typen mit den im Schema angegebenen Typen übereinstimmen.
DataSets hingegen prüfen zur Kompilierungszeit, ob die Typen mit der Spezifikation übereinstimmen.

DataSets sind nur für Sprachen verfügbar, die auf der Java Virtual Machine (JVM) basieren (Scala und Java), und spezifizieren Typen mit *Case-Klassen* oder *Java Beans*.
Sie können daher direkt die Eigenschaften der JVM ausnutzen, was ein Testen zur Kompilierungszeit ermöglicht.

In den meisten Fällen arbeitet man wahrscheinlich mit DataFrames.
Für Spark (in Scala) sind DataFrames einfach DataSets vom Typ *Row*.
Der Typ *Row* ist Sparks interne Darstellung seines optimierten Formats für Daten im Speicher für Berechnungen.
Dieses Format sorgt für hoch spezialisierte und effiziente Berechnungen, da keine JVM-Typen verwendet werden.
JVM-Typen zu verwenden, kann zu hohen Kosten durch Garbage-Collection und Instantiierung von Objekten führen.
Durch die Verwendung von DataFrames und dem Typ *Row* kann Spark mit seinem eigenen internen Format arbeiten, ohne dass diese Kosten anfallen.


(tab:sparkpythontypes)=
**Datentypen**



| Typ in Spark | Typ in Python | Typ in Scala |
| --- | --- | --- |
| ByteType | int oder long. Die Zahlen werden zur Laufzeit in 1-Byte-Zahlen mit Vorzeichen umgewandelt. Zahlenbereich von $-128$ bis $127$ | Byte |
| ShortType | int oder long. Die Zahlen werden zur Laufzeit in 2-Byte-Zahlen mit Vorzeichen umgewandelt. Zahlenbereich von $-32768$ bis $32767$ | Short |
| IntegerType | int oder long. Python hat eine nachsichtige Definition von "Ganzzahl". Zahlen, die zu groß sind, werden von Spark SQL zurückgewiesen, wenn sie IntegerType() verwenden. Es ist die daher die beste Praxis, LongType zu verwenden | Int |
| LongType | long. Die Zahlen werden zur Laufzeit in 8-Byte-Zahlen mit Vorzeichen umgewandelt. Zahlenbereich von $-9223372036854775808$ bis $9223372036854775807$ | Long |
| FloatType | float. Die Zahlen werden zur Laufzeit in 4-Byte-Gleitkommazahlen mit einfacher Genauigkeit umgewandelt. | Float |
| DoubleType | float | Double |
| DecimalType | decimal.Decimal | java.math.BigDecimal |
| StringType | string | String |
| BinaryType | bytearray | Array[Byte] |
| BooleanType | bool | Boolean |
| TimestampType | datetime.datetime | java.sql.Timestamp |
| DateType | datetime.date | java.sql.date |
| ArrayType | list, tuple, oder array | scala.collection.Seq |
| MapType | dict | scala.collection.Map |
| StructType | list oder tuple | org.apache.spark.sql.Row |

### Spark-Typen
Wir haben bereits erwähnt, dass Spark über eine große Anzahl interner Typdarstellungen verfügt.
Sie finden in der Tabelle {ref}`tab:sparkpythontypes` eine Referenztabelle, mit der Sie ganz einfach feststellen können, welcher Typ in Python oder Scala welchem Typ in Spark entspricht.

Um mit den richtigen Scala-Typen zu arbeiten, verwenden Sie z.B.
folgendes:

```{code-block} python
:caption: Scala Datentypen
import org.apache.spark.sql.types._
val b = ByteType
```

Um mit den richtigen Python-Typen zu arbeiten, verwenden Sie z.B.
folgendes:

```{code-block} python
:caption: Python Datentypen
from pyspark.sql.types import *
b = ByteType
```

:::{figure} Bilder/Catalyst1.png
:figclass: margin
:label: fig:cataLyst

Rolle von Catalyst
:::

Dabei ist zu beachten, dass es hier verschiedene Einschränkungen gibt, die Sie der Tabelle {ref}`tab:sparkpythontypes` entnehmen können.

### Ausführung eines Jobs, der die strukturierte API verwendet
In diesem Abschnitt wollen wir zeigen, wie dieser Code in einem Cluster ausgeführt wird.
Dies soll helfen, zu verstehen, wie der Code tatsächlich parallel ausgeführt wird.

Gehen wir also die Ausführung einer einzelnen strukturierten API-Abfrage vom Benutzercode bis zum ausgeführten Code durch.
Hier ist ein Überblick über die Schritte:

:::{figure} Bilder/spark_planing.png
:figclass: margin
:label: fig:planLogik

Ablauf der Erstellung eines logischen Plans in Spark
:::

1. Schreiben von DataFrame/DataSet/SQL Code.
2. Wenn der Code gültig ist, konvertiert Spark ihn in einen logischen Plan.
3. Spark wandelt diesen logischen Plan in einen physischen Plan um und prüft dabei auf Optimierungen.
4. Spark führt dann diesen physischen Plan (RDD-Manipulationen) auf dem Cluster aus.

Um Code auszuführen, müssen wir Code schreiben.
Dieser Code wird dann entweder über die Konsole oder über einen eingereichten Job an Spark übermittelt.
Dieser Code durchläuft dann den *Catalyst Optimizer*, der entscheidet, wie der Code ausgeführt werden soll.
Danach wird ein Plan erstellt, bevor der Code schließlich ausgeführt und das Ergebnis an den Benutzer zurückgegeben wird.
Wir werden im folgenden auf mehr Details dieses Vorgehens eingehen.

### Logische Planung
Die erste Ausführungsphase dient dazu, den Anwendercode in einen logischen Plan umzuwandeln.
Dieser logische Plan stellt lediglich eine Reihe von abstrakten Transformationen dar, die sich nicht auf Executors oder Treiber beziehen, sondern lediglich dazu dienen, die Ausdrücke des Benutzers in die bestmögliche Version umzuwandeln.
Dies geschieht durch die Konvertierung von Benutzercode in einen *nicht aufgelösten logischen Plan*.
Dieser Plan ist nicht aufgelöst, da der Code zwar gültig sein könnte, die Tabellen oder Spalten, auf die er sich bezieht, aber möglicherweise nicht existieren.

### Physische Planung
Spark verwendet dann den sogenannten Katalog, ein Repository aller Tabellen- und DataFrame-Informationen, um Spalten und Tabellen im Analyzer aufzulösen.
Der Analyzer kann den nicht aufgelösten logischen Plan zurückweisen, wenn der erforderliche Tabellen- oder Spaltenname nicht im Katalog vorhanden ist.
Wenn der Analyzer ihn auflösen kann, wird das Ergebnis durch den Catalyst Optimizer geleitet, einer Sammlung von Regeln, die versuchen, den logischen Plan zu optimieren.

Nach der erfolgreichen Erstellung eines optimierten logischen Plans beginnt Spark mit dem physischen Planungsprozess.
Der physische Plan, der oft als Spark-Plan bezeichnet wird, legt fest, wie der logische Plan auf dem Cluster ausgeführt wird, indem er verschiedene physische Ausführungsstrategien generiert und sie mithilfe eines Kostenmodells vergleicht.
Ein Beispiel für einen Kostenvergleich ist die Entscheidung, wie eine bestimmte Verknüpfung ausgeführt werden soll, indem die physischen Attribute einer bestimmten Tabelle betrachtet werden (wie groß die Tabelle ist oder wie groß ihre Partitionen sind).

Die physische Planung führt zu einer Reihe von RDDs und Transformationen.
Dieses Ergebnis ist der Grund, warum Spark als Compiler bezeichnet wird - es nimmt Abfragen in DataFrames, DataSets und SQL und kompiliert sie in RDD-Transformationen.

:::{figure} Bilder/SparkPhyPlaning.png
:figclass: margin
:label: fig:sparkPhysik

Planung des physischen Ausführungsplans in Spark
:::

### Ausführung
Nach der Auswahl eines physischen Plans führt Spark den gesamten Code über RDDs aus, die untergeordnete Programmierschnittstelle von Spark.
Zur Laufzeit führt Spark weitere Optimierungen im nativen Java-Bytecode durch.
Dadurch können ganze Aufgaben oder Phasen während der Ausführung entfernt werden.
Schließlich wird das Ergebnis an den Benutzer zurückgegeben.

### Von logischen Anweisungen zur physischen Ausführung
Um zu verstehen, wie Spark einen Code mit logischen Anweisungen zur physikalischen Ausführung bringt, verwenden wir ein einfaches Beispiel, dargestellt in Quelltext {ref}`lst:sparkJob` Wir verwenden zwei einfache DataFrames, teilen diese neu auf, führen eine Manipulation durch und aggregieren dann einige Werte und sammeln das Endergebnis wieder ein.


```{code-block} python
:label: lst:sparkJob
:caption: Beispiel für einen Sparkjob in Python
# Erstellt einen DataFrame mit den geraden Zahlen von 2 bis 10000000
df1 = spark.range(2, 10000000, 2)
# Erstellt einen DataFrame mit den Zahlen von 2, 6, 10, 14 bis 10000000
df2 = spark.range(2, 10000000, 4)
# Neupartitionierung: Verteilt df1 auf 5 und df2 auf 6 Partitionen
step1 = df1.repartition(5)
step12 = df2.repartition(6)
# Multipliziert alle daten aus df1 mit 5 und speichert dies in step2
step2 = step1.selectExpr("id * 5 as id")
# Erzeugt einen DataFrame, in dem nur die gemeinsamen Daten von df2 und step2 gespeichert sind.
step3 = step2.join(step12, ["id"])
# Summiert die Daten von Step3 auf
step4 = step3.selectExpr("sum(id)")
step4.collect() # [Row(sum(id)=2500000000000)]
```

Dieser Auftrag gliedert sich in die folgenden Phasen und Tasks:
- Stufe 1 mit 8 Tasks
- Stufe 2 mit 8 Tasks
- Stufe 3 mit 5 Tasks
- Stufe 4 mit 6 Tasks
- Stufe 5 mit 200 Tasks
- Stufe 6 mit 1 Tasks

Vielleicht verwirren diese Zahlen im ersten Augenblick.
Wir werden daher nun erläutern, wie sie zustande kommen.
### Stufen
Stufen in Spark stellen Gruppen von Tasks dar, die zusammen ausgeführt werden können, um dieselbe Operation auf mehreren Rechnern gleichzeitig zu berechnen.
Im Allgemeinen versucht Spark, so viel Arbeit wie möglich (d.h.
so viele Transformationen wie möglich innerhalb Ihres Auftrags) in dieselbe Stufe zu packen.
Die Spark-Engine startet neue Stufen nach Shuffles, die wir ja oben schon diskutiert haben.
Ein Shuffle stellt eine physische Neuaufteilung der Daten dar - zum Beispiel das Sortieren eines DataFrames oder das Gruppieren von Daten, die aus einer Datei geladen wurden, nach Schlüsseln (was erfordert, dass Datensätze mit demselben Schlüssel an denselben Knoten gesendet werden).
Diese Art der Neupartitionierung erfordert eine Koordinierung zwischen den Executors, um die Daten zu verschieben.
Daher startet Spark nach jedem Shuffle eine neue Phase und verfolgt die Reihenfolge, in der die Phasen ausgeführt werden müssen, um das Endergebnis zu berechnen.

In dem Job, den wir uns vorhin definiert haben, entsprechen die ersten beiden Phasen dem Befehl `range`, den wir zum Erstellen der DataFrames ausführen.

Wenn man einen DataFrame mit `range` erstellt, hat dieser standardmäßig acht Partitionen, aus diesem Grund haben unsere ersten beiden Stufen jeweils acht Tasks.
Der nächste Schritt ist die Neupartitionierung.
Dabei wird die Anzahl der Partitionen durch Umschichtung der Daten geändert.
Die beiden DataFrames werden im Beispiel dann in fünf bzw.
sechs Partitionen aufgeteilt, was die Anzahl der Tasks in den Stufen 3 und 4 ergibt.

Die Stufen 3 und 4 gelten dabei jeweils für einen DataFrame, wobei für den ersten Frame noch die `selectExpression`- Operation in der gleichen Stufe durchgeführt wird.
Hier handelt es sich um eine nahe Transformation, sodass diese zusammen mit der vorherigen Transformation ausgeführt werden kann.
Die vorletzte 5.Stufe stellt das Join (eine Umschichtung) dar.
Das Join startet ein Shuffle, da jeweils alle Partitionen alle Daten zum Vergleich zusammenfügen müssen.
Ein Shuffle wird in Spark standardmäßig mit 200 Partitionen/Tasks durchgeführt.
Zum Schluss kommt die Aktion, welche die Daten summiert und das Ergebnis ausgibt.
Dies wird mit einem Task gemacht.

Hierbei ist zu beachten, dass wir von den Standard-Einstellungen ausgehen.
In Test-Umgebungen, in denen es vielleicht weniger Arbeiter gibt, auf welche die Arbeit aufgeteilt werden kann, kann die Verteilung anders aussehen.

Ansehen, wie die Phasen eines Jobs aussehen und wie die Aufgaben durch die Tasks erledigt werden, kann man sich über die Spark-Weboberfläche, welche Sie in der Übung kennenlernen werden!

### Tasks
Stufen in Spark bestehen aus Tasks.
Jeder Task entspricht einer Kombination von Datenblöcken (Partitionen) und einer Reihe von Transformationen, die von einem einzigen Executor ausgeführt werden.
Wenn es eine große Partition in einem Datensatz gibt, haben wir genau einen Task.
Wenn es 1.000 kleine Partitionen gibt, können wir auch 1.000 Tasks parallel ausführen, wenn genug Executors vorhanden sind.
Ein Task ist lediglich eine Berechnungseinheit, die auf eine Dateneinheit (die Partition) angewendet wird.
Die Aufteilung der Daten in eine größere Anzahl oder kleinere Anzahl von Partitionen bedeutet, dass mehr Tasks parallel ausgeführt werden können.
Dies ist kein Allheilmittel, aber ein einfacher Ansatzpunkt für die Optimierung.

### Ausführungsdetails
Tasks und Stufen in Spark haben einige wichtige Eigenschaften, die es wert sind, besprochen zu werden.
Erstens ordnet Spark Stufen und Tasks, die zusammen ausgeführt werden können, automatisch in eine Pipeline ein, z.B.
eine Map-Operation gefolgt von einer weiteren Map-Operation.
Zweitens schreibt Spark bei allen Shuffle-Operationen die Daten in einen persistenten Speicher (z.B.
auf eine Festplatte) und kann sie über mehrere Aufträge hinweg wiederverwenden.
Wir werden diese Konzepte nacheinander besprechen.
### Pipelining
Ein wichtiger Teil dessen, was Spark zu einem "In-Memory-Computation-Tool" macht, ist, dass Spark im Gegensatz zu seinen Vorgängern (z.B.
MapReduce) so viele Schritte wie möglich zu einem Zeitpunkt durchführt, bevor es Daten in den Speicher oder auf die Festplatte schreibt.
Eine der wichtigsten Optimierungen, die Spark durchführt, ist das Pipelining, das auf und unterhalb der RDD-Ebene stattfindet.

Beim Pipelining wird jede Abfolge von Operationen, die auf Daten direkt ausgeführt werden kann, ohne dass sie über Knoten verschoben werden müssen, zu einer einzigen Stufe von Aufgaben zusammengefasst, die alle Operationen zusammen ausführt.
Wenn Sie z.B.
ein RDD-basiertes Programm schreiben, das eine Map, dann einen Filter und dann eine weitere Map ausführt, ergibt dies eine einzige Stufe von Tasks, die den Eingabedatensatz zunächst liest, ihn durch die erste Map-Funktion und den Filter leitet und ihn bei Bedarf durch die letzte Map-Funktion leitet.
Diese Pipeline-Version der Berechnung ist viel schneller als das Schreiben der Zwischenergebnisse in den Speicher oder auf die Festplatte.

### Shuffle-Persistenz
Die zweite interessante Eigenschaft ist die Shuffle-Persistenz.
Wenn Spark eine Operation ausführen muss, bei der Daten über Knoten hinweg verschoben werden müssen, wie z.B.
eine Reduce-by-Key-Operation (bei der die Eingabedaten für jeden Schlüssel zunächst von vielen Knoten zusammengeführt werden müssen), kann die Engine kein Pipelining mehr durchführen und führt stattdessen einen netzwerkübergreifenden Shuffle aus.
Spark führt Shuffles immer aus, indem es zunächst die "Quell"-Tasks, also die Tasks, welche die Daten senden, die Shuffle-Dateien auf ihre lokalen Festplatten schreiben lässt.

Anschließend werden in der nächsten Phase, Tasks gestartet und ausgeführt, die die entsprechenden Datensätze aus jeder Shuffle-Datei abrufen und die benötigte Berechnung durchführen (z.B.
Abrufen und Verarbeiten der Daten für einen bestimmten Bereich von Schlüsseln).
Durch das Speichern der Shuffle-Dateien auf der Festplatte kann Spark diese Phase später als die Quellphase ausführen (z.B.
wenn nicht genügend Executors vorhanden sind, um beide gleichzeitig auszuführen), und die Engine kann bei einem Fehler die Reduktionsaufgaben neu starten, ohne alle Eingabeaufgaben erneut auszuführen.

Ein Nebeneffekt der Shuffle-Persistenz ist, dass bei der Ausführung eines neuen Auftrags über Daten, die bereits geshuffelt wurden, die Quellseite des Shuffle nicht erneut ausgeführt werden muss.
Da die Shuffle-Dateien bereits zuvor auf die Festplatte geschrieben wurden, weiß Spark, dass es diese Daten für die Ausführung der späteren Phasen des Auftrags verwenden kann.
In der Spark-Benutzeroberfläche und in den Protokollen werden die Pre-Shuffle-Phasen als *übersprungen* markiert.
Diese automatische Optimierung kann Zeit sparen, wenn mehrere Aufträge mit denselben Daten ausgeführt werden.

:::{exercise} Selbsttestaufgabe 1
Betrachten Sie folgenden PySpark-Code:

  ```{code-block} python
  :caption: Beispiel Code in PySpark
  df = spark.range(1, 1000000)        # 8 Partitionen (Standard)
  step1 = df.repartition(4)
  step2 = step1.selectExpr("id * 2 as id")
  step3 = step2.where("id % 3 = 0")
  step4 = step3.sort("id")
  step4.collect()
  ```

1. Welche der Operationen sind enge Transformationen, welche sind breite Transformationen?
2. In wie viele Stufen (*Stages*) wird Spark diesen Job aufteilen?
   Begründen Sie Ihre Antwort.
3. Welche Stufe ist voraussichtlich die teuerste in Bezug auf Netzwerkkommunikation und warum?
:::

## Ein vollständiges Beispiel zum Abschluss
Zum Abschluss von diesem Kapitel wollen wir Beispiel durchsprechen, welches der "Echten" Arbeit mit Spark vielleicht etwas näher kommt, als die bisherigen Beispiele in diesem Kapitel.
In der Regel arbeitet man in Spark mit externen Daten, die in verschiedenen Formaten (JSON, SQL, CSV) vorliegen können.
Spark bietet dazu unterschiedliche Funktionen an, um dieser Daten in einen DataFrame zu laden.
Wir wollen in diesem Beispiel hier mit CSV Dateien arbeiten.
Sie können das Beispiel im VPN unter <https://grace.fernuni-hagen.de/> nachvollziehen, wenn sie dort im JupyterLab-Terminal eine pyspark Session starten.

### Einlesen von Dateien
Die Grundlage zum Lesen von Dateien bildet der `DataFrameReader`, welcher in einer Spark Session mit `spark.read` aufgerufen werden kann.
Für das Lesen von Dateien kann man verschiedene Werte definieren:
- Das Format der Daten (z.B. csv oder JSON)
- Das Schema
- Den Lese-Modus
- Eine Reihe von Optionen

Das Format, die Optionen und das Schema geben jeweils einen DataFrameReader, welcher dann für weitere Transformationen genutzt werden kann.
Die Parameter sind bis auf eine Ausnahme optional, es muss jedoch der Dateipfad angegeben werden.

Beim Lesen von Daten aus einer externen Quelle stößt man naturgemäß auf fehlerhaft geformte Daten, vor allem, wenn man nur mit halbstrukturierten Datenquellen arbeitet.
Lesemodi legen fest was geschehen soll, wenn Spark auf fehlerhafte Datensätze stößt.
Tabelle {ref}`tab:sparkModi` listet die Lesemodi auf.

(tab:sparkModi)=
**Lesemodi in Spark**


| Modus | Beschreibung |
| --- | --- |
| permissive | Setzt alle Felder auf null, wenn es auf einen beschädigten Datensatz stößt und legt alle beschädigten Datensätze in einer String-Spalte namens `corrupt_records` ab |
| dropMalformed | Löscht die Zeile, die fehlerhafte Datensätze enthält |
| failFast | Schlägt sofort fehl, wenn fehlerhafte Datensätze gefunden werden |

Der Default ist `permissive`.

Wir werden uns hier auf das Lesen von CSV beschränken.
CSV steht für comma-separated-values (Komma-getrennte Werte).
Dabei handelt es sich um ein gängiges Textdateiformat, bei dem jede Zeile einen einzelnen Datensatz darstellt und jedes Feld innerhalb eines Datensatzes meistens durch ein Komma getrennt ist.
CSV-Dateien scheinen zwar gut strukturiert zu sein, sind aber in Wirklichkeit eines der schwierigsten Dateiformate, da in Produktionsszenarien nicht viele Annahmen darüber getroffen werden können, was sie enthalten oder wie sie strukturiert sind.
Aus diesem Grund verfügt der CSV-Reader von Spark über eine Vielzahl von Optionen.
Diese Optionen sollen helfen, mit Problemen umzugehen.
Alle diese Optionen hier vorzustellen, würde zu weit führen, aber einige wichtige sind in Tabelle {ref}`tab:sparkcsv` dargestellt.


(tab:sparkcsv)=
**Optionen für CSV-Dateien in Spark**


| Schlüssel | Werte | Default | Beschreibung |
| --- | --- | --- | --- |
| sep | Jeder char | , | Ein Zeichen, dass die Werte in einer Zeile trennt |
| header | true, false | false | Ein boolesches Flag, das angibt, ob die erste Zeile in den Datei(en) die Namen der Spalten sind. |
| inferSchema | true, false | false | Legt fest, ob Spark Spaltentypen ableiten soll. |
| nullValue | Jeder String | '''' | Erklärt, welches Zeichen einen Nullwert darstellt. |
| nanValue | Jeder String | NaN | Erklärt, welches Zeichen für einen NaN oder fehlenden Wert steht. |


Um eine CSV-Datei zu lesen, müssen wir, wie bei jedem anderen Format auch, zunächst einen DataFrameReader für dieses spezielle Format erstellen.
Hier geben wir das Format CSV an:


```{code-block} python
:caption: Einlesen von Dateien in einen DataFrame
spark.read.format("csv")
```

Danach haben wir die Möglichkeit, ein Schema sowie Modi als Optionen anzugeben.
Quelltext {ref}`lst:read1` zeigt ein Beispiel, in dem wir das Schema aus dem Header übernehmen und die Typen von Spark bestimmen lassen.
In Quelltext {ref}`lst:read2` übernehmen wir die Namen auch aus der Datei, setzten die Typen aber direkt fest.


```{code-block} python
:label: lst:read1
:caption: Einlesen einer Datei mit Schema
spark.read.format("csv")
    .option("header", "true")
    .option("mode", "FAILFAST")
    .option("inferSchema", "true")
    .load("some/path/to/file.csv")
```


```{code-block} python
:label: lst:read2
:caption: Einlesen einer Datei mit eigenen Typen
from pyspark.sql.types import StructField, StructType, StringType, LongType

myManualSchema = StructType([
    StructField("Name", StringType(), True),
    StructField("Beschreibung", StringType(), True),
    StructField("Anzahl", LongType(), False, metadata={"hello":"world"})
  ])
spark.read.format("csv")
    .option("mode", "FAILFAST")
    .option("header", "true")
    .schema(myManualSchema)
    .load("/data/flight-data/csv/2010-summary.csv")
    .show(5)
```

In unserem Beispiel laden wir eine einfache CSV-Datei, die auch keine Fehler hat und lassen die Typen von Spark bestimmen.


```{code-block} python
:caption: Einlesen der Beispiel-Daten
>>> wine = spark.read.format("csv").option("header","true")\
    .option("inferSchema", "true")\
    .load("/tmp/sparkinput/wine.csv")
```

Die Daten werden direkt verteilt geladen.
Nun wollen wir diese Daten bearbeiten.
Wir werden hier nur einige Beispiel-Befehle zeigen, da dies sehr in den Bereich Datenverarbeitung und Datenbanken geht.
Viele Befehle sind bekannten SQL Befehlen sehr ähnlich.
Unser Datensatz enthält eine Sammlung von Daten über verschiedene Rotweine.
Als Erstes lassen wir uns das Schema anzeigen:


```{code-block} python
:caption: Schema des Wine-Datensatzes
>>> wine.schema
StructType([StructField('fixed acidity', DoubleType(), True), StructField('volatile acidity',
    DoubleType(), True), StructField('citric acid', DoubleType(), True), StructField('residual sugar',
    DoubleType(), True), StructField('chlorides', DoubleType(), True),
    StructField('free sulfur dioxide',DoubleType(), True), StructField('total sulfur dioxide',
    DoubleType(), True), StructField('density', DoubleType(), True), StructField('pH', DoubleType(),
    True), StructField('sulphates', DoubleType(),True), StructField('alcohol', DoubleType(), True),
    StructField('quality', IntegerType(), True)])
```

Wie wir sehen, haben wir hier verschiedene Merkmale der Weine, die unterschiedliche Datentypen haben.
Die Werte für `'citric acid'` sind zum Beispiel vom Typ `double`.

Wir wollen nun unsere Weine nach ihrer Qualität sortieren.
Das geht mit dem Befehl "sort".


```{code-block} python
:caption: Sortieren der Daten nach der Qualität
>>> sorted = wine.sort("quality")
```

Wir erinnern uns, dass dies nicht dazu führt, dass die Daten direkt sortiert werden, sondern wir dazu noch eine Aktion ausführen müssen.
Wir wollen uns aber zunächst einmal die "Geschichte" unseres neuen Frames ansehen:


```{code-block} python
:caption: Die Explain Funktion
>>> sorted.explain()
== Physical Plan ==
AdaptiveSparkPlan isFinalPlan=false
+- Sort [quality#28 ASC NULLS FIRST], true, 0
+- Exchange rangepartitioning(quality#28 ASC NULLS FIRST, 200), ENSURE_REQUIREMENTS,
[plan_id=33]
+- FileScan csv [fixed acidity#17,volatile acidity#18,citric acid#19,residual sugar#20,
    chlorides#21,free sulfur dioxide#22,total sulfur dioxide#23,density#24,pH#25,sulphates#26,
    alcohol#27,quality#28] Batched:      false, DataFilters: [], Format: CSV, Location:
InMemoryFileIndex(1 paths)[file:/tmp/sparkinput/wine.csv],      PartitionFilters: [],
PushedFilters: [], ReadSchema: struct<fixed acidity:double,volatile acidity:double,citric
acid:double,residual sugar:double,chlo...
```

Was hier angezeigt wird, ist die Herkunft/Abstammung von Sorted.
Spark kann diese Information nutzen, um im Falle eines Ausfalls, die Daten wiederherzustellen.
Wir wollen nun eine Aktion ausführen, damit die Daten auch tatsächlich sortiert werden.
Dazu lassen wir uns die ersten Zeilen des sortierten Datensatzes anzeigen.


```{code-block} python
:caption: Teile der Beispieldaten
>>> sorted.show(3)
+-------------+----------------+-----------+--------------+---------+----------+
|fixed acidity|volatile acidity|citric acid|residual sugar|chlorides|free sulf.|
+-------------+----------------+-----------+--------------+---------+----------+
|         11.6|            0.58|       0.66|           2.2|    0.074|      10.0|
|         10.4|            0.44|       0.42|           1.5|    0.145|      34.0|
|         10.4|            0.61|       0.49|           2.1|      0.2|       5.0|
+-------------+----------------+-----------+--------------+---------+----------+
only showing top 3 rows
```

### select, selectExpr und where
`select` und `selectExpr` ermöglichen  das DataFrame-Äquivalent von SQL-Abfragen auf einer Datentabelle.

Auf die einfachste Art und Weise können Sie damit Spalten in Ihren DataFrames manipulieren.
Der einfachste Weg ist, die select-Methode zu verwenden und die Spaltennamen als Strings zu übergeben:


```{code-block} python
:caption: Beispiel für select
>>> quality = sorted.select("quality")
>>> quality.show(3)
+-------+
|quality|
+-------+
|      3|
|      3|
|      3|
+-------+
only showing top 3 rows
```

Man kann auch direkt mehrere Spalten auswählen:


```{code-block} python
:caption: Beispiel zwei für select
>>> sorted.select("quality", "residual sugar").show(3)
+-------+--------------+
|quality|residual sugar|
+-------+--------------+
|      3|           2.2|
|      3|           1.5|
|      3|           2.1|
+-------+--------------+
only showing top 3 rows
```

Bevor wir mit unserem Beispiel weiter machen können, müssen wir zunächst einmal ein paar Spalten in unserem DataFrame umbenennen.
Der Grund dafür ist, dass PySpark für Befehle wie *expr()* und *selectExpr()* nicht gut mit Leerzeichen umgehen kann.

Manuell können Sie dafür jede Spalte, die Leerzeichen hat, mit `withColumnRenamed` umbenennen:


```{code-block} python
:caption: Umbenennen der Spalten  Beispiel 1
>>> test = sorted.withColumnRenamed("fixed acidity", "fixed_acidity")
```

Eine Alternative - es gibt hier viele Möglichkeiten - ist es erst eine Liste mit den neuen Spaltennamen zu erstellen und diese dann zu verwenden, um aus unserem alten DataFrame einen neuen, mit den neuen Spaltennamen, zu erstellen:


```{code-block} python
:caption: Umbenennen der Spalten Beispiel 2
>>> NewColumns=(column.replace(' ', '_') for column in sorted.columns)
>>> sorted = sorted.toDF(*NewColumns)
```

Nun können wir beginnen, mit unseren Daten ein wenig zu rechnen und zu arbeiten.
Dafür importieren wir zunächst ein paar weitere Funktionen.


```{code-block} python
:caption: Import einiger Funktionen
>>> from pyspark.sql.functions import avg, max, min
```

Wir zeigen nun ein paar Beispiele, wie wir unseren DataFrame bearbeiten wollen.
Das Ziel ist es, eine Liste mit den besten und schlechtesten süßen Weinen zu erhalten.
Da wir bisher unsere Daten noch gar nicht kennen, wollen wir zunächst für die Qualität und den Zuckergehalt, das Minimum, das Maximum und den Durchschnitt berechnen.
Dies können wir mit dem `select` Befehl erreichen:


```{code-block} python
:caption: Berechnung einiger statistischer Werte 1
>>> quality = sorted.select(min("quality"), max("quality"), avg("quality"))
```

Da wir die Werte im Folgenden brauchen werden, verwenden wir nun ein `collect()`.
Der Befehl sorgt dafür, dass die Transformation tatsächlich ausgeführt wird und speichert das Ergebnis in einer lokalen Python-Variable, genauer gesagt in einer Liste.
Auf die Elemente der Liste können wir dann zugreifen:


```{code-block} python
:caption: Verwendung der Ergebnisse mit Collect
>>> quality_val= quality.collect()
>>> quality_val
[Row(min(quality)=3, max(quality)=8, avg(quality)=5.6360225140712945)]
>>> quality_val[0]
Row(min(quality)=3, max(quality)=8, avg(quality)=5.6360225140712945)
>>> quality_val[0][1]
8
```

Für den Zuckergehalt machen wir das gleiche, allerdings in einer Zeile:


```{code-block} python
:caption: Berechnung einiger statistischer Werte 2
>>> sugar_val= sorted.select(min("residual_sugar"), max("residual_sugar"),\
    avg("residual_sugar")).collect()
```

Wir wollen nun im nächsten Schritt diese Werte verwenden, um unsere Daten zu filtern.
Dafür erstellen wir zunächst eine Liste mit allen *süßen* Weinen.
Wir definieren die süßen Weine als die Weine, deren Zuckergehalt *größer* ist als der Durchschnitt.
Hier verwenden wir einen kleinen Trick in Python.
Da wir Spark nur Strings übergeben, erstellen wir zunächst einen String, der unseren Filter enthält.
Danach übergeben wir diesen String der `where` Filter-Funktion:


```{code-block} python
:caption: Verwendung von where
>>> filter = f"residual_sugar > {sugar_val[0][2]}"
>>> filter
'residual_sugar > 2.5388055034396495'
>>> sweet_wine = sorted.where(filter)
```

Nun filtern wir aus den süßen Weinen die besten und schlechtesten nach ihrer Qualität:


```{code-block} python
:caption: Sortieren mit Filter
>>> sweet_best = sweet_wine.where(f"quality = {quality_val[0][1]}")
>>> sweet_worst = sweet_wine.where(f"quality = {quality_val[0][0]}")
```

Zum Schluss wollen wir uns von diesen beiden Listen nur ein paar Werte anzeigen lassen und gleichzeitig die Qualität auf einen Bereich, beginnend bei der 0, normieren.
Dafür verwenden wir `SelectExpr`.
Dieser Befehl ermöglicht es, auf eine Auswahl aus unserem DataFrame auch gleich eine Expression anzuwenden.
In unserem Beispiel ziehen wir von der Qualität das Minimum ab.


```{code-block} python
:caption: Verwendung von selectExpr
>>> sweet_best = sweet_best.selectExpr("fixed_acidity", "pH", "residual_sugar",\
f"quality-{quality_val[0][0]} as quality")
>>> sweet_worst = sweet_worst.selectExpr("fixed_acidity", "pH", "residual_sugar",\
f"quality-{quality_val[0][0]} as quality")
>>> sweet_best.show()
+-------------+----+--------------+-------+
|fixed_acidity|  pH|residual_sugar|quality|
+-------------+----+--------------+-------+
|          7.9|3.35|           3.6|      5|
|         10.3|3.23|           6.4|      5|
|          5.6|3.56|           1.4|      5|
|         12.6|2.88|           2.2|      5|
|         11.3|3.22|           5.2|      5|
|          9.4|3.15|           2.8|      5|
|         10.7|3.15|           2.6|      5|
|         10.7|3.15|           2.6|      5|
|          5.0|3.72|           2.0|      5|
|          7.8|3.46|           2.3|      5|
|          9.1|3.21|           1.8|      5|
|         10.0|2.98|           1.9|      5|
|          7.9| 3.2|           2.5|      5|
|          8.6|3.35|           1.8|      5|
|          5.5| 3.5|           1.8|      5|
|          7.2|3.23|           1.7|      5|
|          7.2|3.23|           2.0|      5|
|          7.4|3.24|           1.8|      5|
+-------------+----+--------------+-------+

>>> sweet_worst.show()
+-------------+----+--------------+-------+
|fixed_acidity|  pH|residual_sugar|quality|
+-------------+----+--------------+-------+
|         11.6|3.25|           2.2|      0|
|         10.4|3.16|           2.1|      0|
|          7.4|3.63|          4.25|      0|
|         10.4|3.38|           1.5|      0|
|          8.3|3.48|           3.4|      0|
|          7.6| 3.5|           2.1|      0|
|          6.8|3.32|           1.2|      0|
|          7.3|3.31|           2.1|      0|
|          7.1| 3.4|           5.7|      0|
|          6.7|3.55|           1.8|      0|
+-------------+----+--------------+-------+
```

Wir haben das Ganze nun einmal im interaktiven Modus ausgeführt.
Alternativ können wir uns das Ganze auch als Skript submitten.
Das Skript sähe entsprechend so aus:


```{code-block} python
:caption: Vollständiges Skript
import os
import sys
from operator import add
from pathlib import Path
from pyspark.sql.functions import max, min, avg
from pyspark.sql import SparkSession

if __name__ == "__main__":
    # application name
    NAME = os.getenv("JUPYTERHUB_USER", "unknown_user") + "_" + Path(__file__).name
    # name to show in history server
    os.environ["SPARK_USER"] = NAME

    spark = SparkSession.builder.appName(NAME).getOrCreate()
    wine = (
        spark.read.format("csv")
        .option("header", "true")
        .option("inferSchema", "true")
        .load("/tmp/sparkinput/wine.csv")
    )
    sorted = wine.sort("quality")
    NewColumns = (column.replace(" ", "_") for column in sorted.columns)
    sorted = sorted.toDF(*NewColumns)
    quality_val = sorted.select(
        min("quality"), max("quality"), avg("quality")
    ).collect()
    sugar_val = sorted.select(
        min("residual_sugar"), max("residual_sugar"), avg("residual_sugar")
    ).collect()
    sweet_wine = sorted.where(f"residual_sugar > {sugar_val[0][2]}")
    sweet_best = sweet_wine.where(f"quality = {quality_val[0][1]}")
    sweet_worst = sweet_wine.where(f"quality = {quality_val[0][0]}")
    sweet_best.show()
    sweet_worst.show()
    spark.stop()
```

:::{exercise} Selbsttestaufgabe 2
Erweitern Sie das Wine-Beispiel aus diesem Kapitel.
Laden Sie denselben Datensatz und führen Sie folgende Analysen durch:
1. Berechnen Sie für jede Qualitätsstufe (Spalte `quality`) den Durchschnitt des Alkoholgehalts (Spalte `alcohol`) und den Durchschnitt des Säuregehalts (`fixed_acidity`).
   Sortieren Sie das Ergebnis absteigend nach Qualität.
   *Hinweis:* Verwenden Sie `groupBy("quality").agg(...)`.
2. Zählen Sie, wie viele Weine es pro Qualitätsstufe gibt.
3. Ist `groupBy` eine enge oder breite Transformation?
   Welche Auswirkung hat das auf die Anzahl der Stufen des Jobs?
:::

Dieses Beispiel sollte Ihnen nun ein kleines Gefühl dafür geben, wie man mit Spark arbeiten kann.
Der tatsächliche Umfang von Spark ist dabei natürlich sehr viel größer.
Sie merken aber auch: Sie selbst haben mit der eigentlichen Parallelisierung gar nichts mehr zu tun – das wird alles von Spark übernommen.
Sie arbeiten nur noch mit DataFrames.


:::{admonition} Zusammenfassung
In diesem Kapitel haben wir uns mit der praktischen Nutzung von Spark und den wichtigsten Konzepten hinter seiner Ausführung beschäftigt:
- Spark-Anwendungen werden über eine **SparkSession** gesteuert.
  Im interaktiven Modus kann man direkt Befehle eingeben; im Batch-Modus werden vollständige Jobs mit `spark-submit` an den Cluster übermittelt.
- Die wichtigste Datenstruktur ist der **DataFrame** – eine unveränderliche, verteilt gespeicherte Tabelle mit Zeilen und Spalten.
  Operationen auf DataFrames werden als **Transformationen** ausgedrückt, die erst durch eine **Aktion** tatsächlich ausgeführt werden (*Lazy Evaluation*).
- Transformationen sind entweder **eng** (eine Partition erzeugt eine Partition, kein Datenaustausch) oder **breit** (Daten müssen über Knoten hinweg verschoben werden, *Shuffle*).
- Spark übersetzt DataFrame-Code über den **Catalyst-Optimizer** in einen optimierten physischen Plan aus RDD-Transformationen.
  Dieser Plan wird in **Stufen** (*Stages*) aufgeteilt, wobei jeder Shuffle eine neue Stufe einleitet.
  Jede Stufe besteht aus **Tasks**, die parallel auf den Partitionen ausgeführt werden.
- Zur Laufzeit wendet Spark **Pipelining** an, um enge Transformationen in einer einzigen Stufe zusammenzufassen und so Schreibvorgänge auf die Festplatte zu minimieren.
- Externe Daten (CSV, JSON, Parquet u.a.) werden über den `DataFrameReader` geladen.
  Grundlegende Operationen wie `select`, `where`, `groupBy` und `selectExpr` erlauben eine SQL-ähnliche Verarbeitung, ohne dass man sich um die Parallelisierung kümmern muss.
:::

## Lösungen der Selbsttestaufgaben


:::{dropdown} Lösung Selbsttestaufgabe 1
1. **Enge vs. breite Transformationen:**
   - `repartition(4)` – *breite* Transformation (Shuffle, Daten werden über alle Knoten neu verteilt)
   - `selectExpr("id * 2 as id")` – *enge* Transformation (jede Partition wird unabhängig transformiert)
   - `where("id % 3 = 0")` – *enge* Transformation (Filter, keine Abhängigkeit zwischen Partitionen)
   - `sort("id")` – *breite* Transformation (Shuffle, alle Partitionen müssen koordiniert werden)

2. **Anzahl der Stufen:** Spark startet eine neue Stufe nach jedem Shuffle.
   Es gibt zwei Shuffles: `repartition` und `sort`.
   Dazu kommt die initiale Stufe für `range`.
   Das ergibt **3 Stufen**:
   1. Stufe 1: `range` (8 Tasks, Standard)
   2. Stufe 2: `repartition` + `selectExpr` + `where` (4 Tasks; die engen Transformationen werden per Pipelining in derselben Stufe zusammengefasst)
   3. Stufe 3: `sort` + `collect` (200 Tasks, Standard-Shuffle-Parallelität)

3. **Teuerste Stufe:** Die `sort`-Stufe (Stufe 3) ist am teuersten, da ein globales Sortieren einen vollständigen Shuffle erfordert – alle 4 Partitionen müssen ihre Daten an bis zu 200 Reduce-Tasks senden, was den größten netzwerkübergreifenden Datenaustausch verursacht.
:::


:::{dropdown} Lösung Selbsttestaufgabe 2
1. Durchschnitt von Alkohol und Säure pro Qualitätsstufe:
     ```{code-block} python
     :caption: Lösung um die Säure pro Qualitätsstufe zu evaluieren
     from pyspark.sql.functions import avg, count
     wine = spark.read.format("csv") \
         .option("header", "true") \
         .option("inferSchema", "true") \
         .load("/tmp/sparkinput/wine.csv")
     NewColumns = (col.replace(" ", "_") for col in wine.columns)
     wine = wine.toDF(*NewColumns)
     result = wine.groupBy("quality") \
         .agg(avg("alcohol").alias("avg_alcohol"),
              avg("fixed_acidity").alias("avg_acidity")) \
         .sort("quality", ascending=False)
     result.show()
     ```
2. Anzahl der Weine pro Qualitätsstufe:
     ```{code-block} python
     :caption: Lösung
     wine.groupBy("quality").agg(count("*").alias("anzahl")) \
         .sort("quality").show()
     ```
3. `groupBy` ist eine **breite** Transformation, da alle Zeilen mit demselben Qualitätswert auf denselben Knoten gebracht werden müssen (Shuffle).
   Das bedeutet, dass Spark mindestens zwei Stufen benötigt: eine für das Einlesen der Daten und eine nach dem Shuffle für die Aggregation.
:::