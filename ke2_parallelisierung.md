# Ansätze zur Parallelisierung und Parallele Programmiermodelle

:::{admonition} Lernziele
Nach diesem Kapitel können Sie:
- die drei grundlegenden Parallelisierungsansätze – temporäre Parallelität (Pipelining), Datenparallelität und Task-Graphen – erklären und deren Vor- und Nachteile benennen,
- den Speedup für Pipeline- und Datenparallelitäts-Szenarien berechnen,
- das PRAM-Modell (EREW, CREW, CRCW) beschreiben und einfache Algorithmen im Work-Time-Paradigma formulieren,
- wichtige Netzwerktopologien (Ring, 2D-Gitter, Torus, Hyperwürfel) anhand ihrer Bandbreite, Bisektionsbandbreite und maximalen Hop-Distanz vergleichen.
:::

In diesem Kapitel wollen wir uns damit beschäftigen, was es eigentlich bedeutet, ein Programm zu parallelisieren und welche Ansätze beziehungsweise Strategien es hier gibt. Wir starten mit drei konkreten Parallelisierungsmustern, die wir am anschaulichen Beispiel der Klausurkorrektur entwickeln: Pipelining, Datenparallelität (statisch und dynamisch) sowie die Abhängigkeitsstruktur zwischen Teilaufgaben in Form von Task-Graphen. Anschließend führen wir theoretische Modelle ein, mit denen sich parallele Algorithmen maschinenunabhängig beschreiben und bewerten lassen: das PRAM-Modell für Shared-Memory-Systeme und Verbindungsnetzwerke für verteilte Systeme.

Je nach Aufgabe und Fragestellung gibt es verschiedene Möglichkeiten, eine Aufgabe parallel zu erledigen.

## Möglichkeiten zur Parallelisierung
Wir wollen unterschiedliche Ansätze zur Parallelisierung an einem praktischen Beispiel verdeutlichen: Wir betrachten eine Klausur mit vier etwa gleich aufwendigen Aufgaben, welche die Studierenden bearbeiten müssen.
An der Prüfung nehmen 1000 Studierende teil.
Im Anschluss muss die Prüfung korrigiert werden.

:::{figure} Bilder/single_teacher.png
:figclass: margin
:label: fig:singleTeacher

Bearbeitung der Aufgabe durch eine Lehrkraft
:::

Eine einzelne Lehrkraft könnte hier wie folgt arbeiten:
1. Sie nimmt eine Prüfung vom Stapel der Prüfungen.
2. Sie korrigiert die erste Aufgabe
3. Sie wiederholt Schritt zwei für die Aufgaben 2, 3 und 4.
4. Sie benotet die Prüfung.
5. Sie legt die Klausur auf einen Stapel mit korrigierten Klausuren.
6. Sie wiederholt die Schritte 1-5, bis alle Klausuren korrigiert sind.

Wenn sie für die Korrektur einer Klausur $p$ Minuten braucht, braucht sie bei $n$ Klausuren $t(1)=n \cdot p$.
Es gibt nun verschiedene Methoden, dies zu parallelisieren, was in diesem Fall heißt die Korrektur auf mehrere Lehrkräfte aufzuteilen.

:::{figure} Bilder/temporal_teacher.png
:figclass: margin
:label: fig:tempTeacher

Temporäre Parallelität bei der Klausurkorrektur
:::

### Temporäre Parallelität
Wir haben nun insgesamt vier Lehrkräfte zur Verfügung, welche die Klausuren gemeinsam korrigieren sollen.
Wir stellen uns dafür vor, dass diese Lehrkräfte in einer Reihe sitzen.

Die erste Lehrkraft korrigiert die ersten Aufgaben und gibt dann die Klausur an die zweite Lehrkraft weiter, die mit der Korrektur der zweiten Aufgabe beginnt.
Die dritte Lehrkraft korrigiert die dritte Aufgabe, die vierte die vierte.
Die erste Lehrkraft nimmt, nachdem sie mit ihrem Teil fertig ist,  sofort die zweite Klausur und korrigiert darin die erste Aufgabe.

In Abbildung {ref}`fig:tempTeacher` wird offensichtlich, dass bei der Korrektur der ersten drei Klausuren einige Lehrkräfte untätig sind.
Ab der vierten Klausur sind jedoch alle Lehrkräfte mit der Korrektur beschäftigt: Lehrkraft 1 korrigiert A1 von Klausur 4, Lehrkraft 2 korrigiert A2 von Klausur 3, Lehrkraft 3 korrigiert A3 von Klausur 2 und Lehrkraft 4 korrigiert A4 von der 1.
Klausur.
[^1]

Wenn für die Korrektur jeder Aufgabe genau 5 Minuten benötigt werden, dann wird die erste Klausur nach 20 Minuten fertig sein.
Danach wird alle 5 Minuten eine weitere Klausur fertiggestellt.
Die Gesamtzeit für die Korrektur von 1000 Klausuren beträgt $20 + (999 \cdot 5)$ = 5015 Minuten.
Diese Zeit entspricht etwa (1/4) der Zeit, die eine Lehrkraft alleine benötigt.

Wir können die oben genannten Punkte wie folgt quantifizieren:
- Die Anzahl der Aufträge (Klausuren) sei $n$
- Die Zeit für die Erledigung eines Auftrages sei $p$
- Jede Arbeit sei in $k$ Aufgaben unterteilbar und jede Aufgabe werde von einer anderen Person erledigt.
- Die Zeit für die Erledigung jeder Aufgabe sei  $\frac{p}{k}$.
- Zeit für die Erledigung von $n$ Aufträgen ohne Pipeline-Verarbeitung ist  $np$.

Dann gilt für die Erledigung von $n$ Aufträgen mit einer Pipeline von $k$ Lehrkräften:
$$
t(k)=p+(n-1)\frac{p}{k} = p\frac{k+n-1}{k}
$$
Für den Speedup gilt dann:
$$
S(k) = \frac{np}{p\frac{k+n-1}{k}} = \frac{k}{1+\frac{k-1}{n}}
$$
Wenn $n>>k$ ist, dann geht $\frac{k-1}{n}$ gegen $0$ und der Speedup gegen k.

Diese Methode ist eine Parallelverarbeitungsmethode, da vier Lehrkräfte parallel arbeiten, d.h, gleichzeitig, um einen Auftrag in kürzerer Zeit zu erledigen.
Da diese Methode einen Auftrag in eine Reihe von Aufgaben aufteilt, die zeitlich überlappend ausgeführt werden, spricht man von zeitlicher oder temporärer Parallelität.

Sie kennen ein solches Verfahren vielleicht schon als Fließbandverarbeitung oder als *Pipeline*-Verarbeitung aus der Veranstaltung Computersysteme 2. Dies ist eine Technologie aus der Prozessorarchitektur, welche die gleichzeitige Bearbeitung mehrerer Befehle ermöglicht.
Diese Methode der Parallelverarbeitung ist geeignet, wenn:

- Die auszuführenden Aufträge (hier: Klausurkorrektur) sind identisch.
- Ein Auftrag kann in viele unabhängige Aufgaben aufgeteilt werden.
  Das heißt, jede Aufgabe kann unabhängig von anderen Aufgaben ausgeführt werden und jede Aufgabe kann von einer anderen Person ausgeführt werden.
- Die Zeit, die für jeden Auftrag benötigt wird, ist gleich.
  Das Gleiche gilt für jede Teilaufgabe.
- Die Zeit, die benötigt wird, um einen Auftrag von einer Person zur  nächsten zu schicken, ist vernachlässigbar im Vergleich zur Zeit, die für die Erledigung einer Teilaufgabe benötigt wird.
- Die Anzahl der Teil-Aufgaben ist viel kleiner als die Gesamtzahl der zu erledigenden Aufträge.

Die größten Probleme, wenn diese Methode verwendet wird, sind:
- Synchronisierung:
  Für jede Aufgabe in der Pipeline sollte die gleiche Zeit verwendet werden, damit ein Auftrag reibungslos in der Pipeline fließen kann, ohne dass es zu Verzögerungen kommt.
- Blasen in der Pipeline:
  Wenn einige Aufgaben in einem Auftrag fehlen, bilden sich *Blasen* in der Pipeline.
  Wenn z. B. in einigen Klausuren nur zwei Fragen beantwortet wurden,  werden zwei Lehrkräfte gezwungen sein, während der ihnen für die Klausur zugewiesenen Zeit untätig zu sein.
- Fehlertoleranz:
  Das System ist nicht fehlertolerant.
  Wenn eine Lehrkraft eine Kaffeepause macht, wird die gesamte Pipeline durcheinandergebracht.
- Kommunikation zwischen den Aufgaben:
  Die Zeit für die Weitergabe von Klausuren zwischen den Lehrkräften in der Pipeline sollte viel kürzer sein als die Zeit, die für die Korrektur einer Antwort durch eine Lehrkraft benötigt wird.
- Skalierbarkeit:  Die Anzahl der in der Pipeline arbeitenden Lehrkräfte kann nicht über eine bestimmte Grenze erhöht werden.
  Die Anzahl der Lehrkräfte hängt davon ab, wie viele unabhängige Fragen eine Klausur hat.

Trotz dieser Probleme ist diese Methode eine sehr effektive Technik zur Nutzung der Parallelität, da die Möglichkeit, zeitliche Parallelität in vielen Aufgaben zu nutzen, leicht zu erkennen ist.
Sie ist sehr effizient, da jede Stufe in der Pipeline optimiert werden kann, um eine bestimmte Aufgabe gut zu erledigen.
(Wir wissen zum Beispiel, dass eine Lehrkraft, welche die Antwort auf eine Frage in allen Klausuren korrigiert, bald ein *Experte* in der Korrektur dieser Antwort sein wird, und diese dann schneller korrigieren kann.
Pipelining wird ausgiebig beim Prozessor-Design verwendet und findet i.d.R.
explizit im Prozessor statt.

:::{exercise} Selbsttestaufgabe 1
Eine Klausur hat vier Aufgaben.
Die Korrektur jeder Aufgabe braucht unterschiedlich lang.
Frage 1 braucht 2 Minuten, Frage 2 braucht 3 Minuten, Frage 3 braucht 2,5 Minuten und Frage 4 braucht 4 Minuten.
Was ist der Speedup, wenn man die Korrektur der 1000 Klausuren mit Pipelining/Temporäre Parallelität parallelisiert?
Angenommen, die Klausuren können ohne extra Kosten zwischen den Lehrkräften gelagert werden.
Wie viel Idle-Time haben die Lehrkräfte?
:::

### Datenparallelität
Eine andere Möglichkeit, die Korrektur der Klausur aufzuteilen, ist es, anstatt einzelne Aufgaben aufzuteilen, die Klausuren aufzuteilen, so dass jede Lehrkraft für einen bestimmten Anteil der Klausuren zuständig ist. Die einfachste Möglichkeit dies zu tun,  ist, dass jede unserer vier Lehrkräfte genau ein Viertel des gesamten Stapels der Klausuren erhält und diese dann, unabhängig von den anderen Lehrkräften, korrigiert.
Dies nennt man *Datenparallelität*, da alle Lehrkräfte die *gleiche* Aufgabe, nur auf *unterschiedlichen* Daten ausführen.

Diese Methode braucht kaum Kommunikation.
Zu Beginn müssen die Klausuren verteilt werden.
Am Ende können sich die Lehrkräfte dann noch einmal über den Notenschnitt oder die Punkteverteilung bei den einzelnen Aufgaben austauschen.
Auch hier können wir wieder eine Betrachtung des Speedups machen:
- Die Zeit für die Verteilung der Aufträge und die Synchronisation am Schluss zwischen $k$ Lehrkräften sei $kq$.
  Beachten Sie, dass diese Zeit proportional zur Anzahl der Lehrkräfte ist.
- Die Zeit für die Erledigung von n Aufträgen durch eine einzige Lehrkraft sei wieder $np$

:::{figure} Bilder/datap_teacher.png
:figclass: margin
:label: fig:DataTeacher

Bearbeitung der Aufgabe mit Datenparallelität
:::

Für die Zeit für die Erledigung von $n$ Aufträgen durch $k$ Lehrkräfte gilt:
$$
t(k) = kq + \frac{np}{k}
$$
Für den Speedup gilt:
$$
S(k) = \frac{np}{kq+\frac{np}{k}}=\frac{knp}{k^2q+np}=\frac{k}{1+\frac{k^2q}{np}}
$$
Wenn $k^2q<<np$ ist, geht der Speedup gegen $k$.

Beachten Sie, dass die Beschleunigung nicht direkt proportional zur Anzahl der Lehrkräfte ist, da die Zeit für die Verteilung der Aufgaben an die Lehrkräfte (ein unvermeidbarer Overhead) mit der Anzahl der Lehrkräfte zunimmt.

Die Hauptvorteile dieser Methode sind:
- Es ist keine Synchronisation zwischen den Lehrkräften erforderlich.
  Jede Lehrkraft kann unabhängig arbeiten und in ihrem eigenen Tempo korrigieren.
- Das Problem der Luftblasen gibt es nicht.
  Wenn eine Frage in einer Arbeit unbeantwortet bleibt, verkürzt sich nur die Zeit für die Korrektur dieser Arbeit.
- Diese Methode ist fehlertoleranter.
  Eine der Lehrkräfte kann eine Kaffeepause machen, ohne die Arbeit der anderen zu beeinträchtigen.
- Es ist während der Korrektur keine Kommunikation zwischen den Lehrkräften erforderlich, da jede Lehrkraft unabhängig arbeitet.
  Daher gibt es keine Verzögerung bei der Kommunikation zwischen den Aufgaben.

Aber auch diese Methode hat ein paar Schwächen:
- Die Zuweisung der Aufträge an die einzelnen Lehrkräfte ist im Voraus festgelegt.
  Dies wird als *statische* Zuweisung bezeichnet.
  Wenn also eine Lehrkraft langsam ist, wird die Fertigstellung des gesamten Auftrags verlangsamt.
  Wenn eine andere Lehrkraft viele nicht ausgefüllte Klausuren erhält, wird sie ihre Arbeit vorzeitig beenden und danach untätig sein, bis die anderen Lehrkräfte fertig sind.
  Daher ist eine statische Zuweisung von Aufgaben nicht immer effizient.
- Wir müssen in der Lage sein, die Menge der Aufgaben in Teilmengen von voneinander unabhängigen Aufträgen zu unterteilen.
  Jede Teilmenge sollte die gleiche Zeit für die Fertigstellung benötigen.
- Jede Lehrkraft muss in der Lage sein, die Antworten auf alle Fragen zu korrigieren.
  Dies ist im Gegensatz zum Pipelining, bei dem jede Lehrkraft auf die Korrektur einer Frage spezialisiert ist.
- Die Zeit, die benötigt wird, um eine Menge von Aufträgen in gleiche Teilmengen von Aufträgen zu unterteilen, sollte gering sein.
  Außerdem sollte die Anzahl der Teilmengen im Vergleich zur Anzahl der Aufgaben klein sein.

In der Praxis gibt es jedoch viele Situationen (z.B.
die Verteilung von Teilen eines Arrays auf Prozessoren), in denen die Zeit für die Aufgabenverteilung vernachlässigbar ist, da nur die Start- und Array-Indizes an die einzelnen Prozessoren weitergegeben werden.
In solchen Fällen beträgt die Effizienz von Datenparallelität fast 100 %.

:::{exercise} Selbsttestaufgabe 2
Betrachten Sie den Fall aus der letzten Selbsttestaufgabe.
Wie sieht der Speedup aus, wenn die Korrektur mit Datenparallelität von vier Lehrkräften durchgeführt wird?
Die Verteilung der Klausuren an alle Lehrkräfte zu Beginn dauert 5 Minuten.
:::

### Datenparallelität mit dynamischer Lastverteilung
Ein Nachteil, der im vorherigen Abschnitt beschriebenen Methode ist, dass die Aufträge, also das Korrigieren der Klausuren, unterschiedlich lange dauern können und es dadurch zu einer ungleichen Auslastung zwischen den Lehrkräften kommt.Die Fertigstellung der gesamten Arbeit hängt damit immer von dem *langsamsten* Korrektor ab.

Eine Methode dies zu verbessern ist eine *dynamische Verteilung* der Last.

:::{figure} Bilder/dynamic_teacher.png
:figclass: margin
:label: fig:dynamicTeacher

Bearbeitung der Aufgabe mit dynamischer Lastverteilung
:::

Bei dieser Methode gibt es eine Prüfungsleitung, die jeder Lehrkraft eine Klausur übergibt.
Den Rest behält sie zunächst für sich.
Alle Lehrkräfte korrigieren gleichzeitig die ausgehändigten Klausuren.
Eine Lehrkraft, die eine Korrektur abgeschlossen hat, geht zur Prüfungsleitung, gibt die korrigierte Klausur ab und holt sich eine weitere Klausur.

Wenn eine zweite Lehrkraft eine Korrektur zur gleichen Zeit abschließt, stellt sie sich in der Schlange vor der Prüfungsleitung an und wartet, bis sie an der Reihe ist.
Das Verfahren wird so lange wiederholt, bis alle Klausuren korrigiert sind.
Der Hauptvorteil dieser Methode besteht darin, dass die den einzelnen Lehrkräften zugewiesene Arbeit dynamisch mit dem Arbeitsfortschritt abgeglichen wird.
Eine Lehrkraft, die ihre Arbeit schnell beendet, erhält sofort eine weitere Klausur und ist nicht gezwungen, untätig zu sein.
Außerdem kann die Zeit für die Korrektur einer Arbeit sehr unterschiedlich sein, ohne dass ein Engpass entsteht.
Die Methode wird nicht durch Blasen, d.h. unbeantwortete Fragen oder leere Antworten, beeinträchtigt.
Die Gesamtzeit für die Korrektur der Arbeiten wird auf ein Minimum reduziert.

Aber auch diese Methode hat einige Nachteile:
- Wenn mehrere Lehrkräfte gleichzeitig eine Klausur zu Ende korrigiert haben, erhält nur eine von ihnen sofort den nächsten Bogen, da die Prüfungsleitung jeweils nur eine Lehrkraft betreuen kann.
  Die anderen Lehrkräfte müssen in einer Warteschlange warten, bis sie ihre nächste Klausur erhalten.
- Die Prüfungsleitung kann zu einem Engpass werden.
  Wenn sie eine Kaffeepause macht, sind alle Lehrkräfte untätig!
  Eine Lehrkraft, die eine Kaffeepause macht, führt jedoch nicht zum Zusammenbruch des Systems.
- Die Prüfungsleitung selbst ist zwischen der Ausgabe der Arbeiten untätig.
- Es ist schwierig, die Zahl der Lehrkräfte zu erhöhen, da dies  die Wahrscheinlichkeit erhöht, dass viele Lehrkräfte ihre Aufgaben gleichzeitig erledigen, was zu langen Warteschlangen führen kann.

Einige dieser Probleme kann man verbessern, indem z.B.
die Lehrkräfte jeweils nicht nur eine Klausur erhalten, sondern direkt einen Stapel von Klausuren.
Je nachdem wie viele Klausuren dies sind, ist dann jedoch wieder die Gefahr der ungleichmäßigen Auslastung vorhanden.

Es ist, je nachdem wie die Organisation unter den Lehrkräften ist, auch nicht immer notwendig, eine explizite Prüfungsleitung zu haben, welche die Klausuren verteilt.
Hier könnte auch ein einfacher Stapel verwendet werden, von dem jeweils nur eine Lehrkraft gleichzeitig Klausuren entnehmen kann und einen anderen Stapel, auf den jeweils nur eine Lehrkraft die Klausuren zurückgeben kann.
Auch im parallelen Programmieren können solche Situationen durch geeignete Synchronisationsmechanismen gelöst werden.
Schwierig wird es nur dann, wenn nicht alle Beteiligten Zugriff auf diese gemeinsame Ressource haben.
In unserem Beispiel könnte es z. B. auch sein, dass die Lehrkräfte Zuhause korrigieren und die Klausuren zunächst verschickt werden müssen.
In diesem Fall muss eine Koordination die Anfragen nach neuen Klausuren verwalten und diese entsprechend verschicken, was natürlich den Overhead zusätzlich erhöht.

Wir werden nun die Skalierbarkeit dieser dynamischen Zuweisungsmethode für unser Problem der Klausurkorrektur analysieren:

Die Gesamtzahl der Arbeiten sei $n$.

Wenn keine Parallelverarbeitung eingesetzt wird, ist die Zeit für die Korrektur von $n$ Arbeiten $np$, wobei $p$ die *durchschnittliche* Zeit für die Korrektur einer Arbeit ist.

Es seien $k$ Lehrkräfte beschäftigt, die parallel arbeiten.
Die Zeit, die eine Lehrkraft wartet, um eine Klausur von der Prüfungsleitung zu erhalten und an die Prüfungsleitung zurückzugeben, ist im Durchschnitt $q$.

Die Zeit, die jede Lehrkraft benötigt, um eine Arbeit zu erhalten, zu benoten und zurückzugeben, ist dann also $q+ p$

Unter der Annahme, dass jede Lehrkraft im Durchschnitt $n/k$ Arbeiten korrigiert und alle Lehrkräfte gleichzeitig arbeiten, beträgt die Gesamtzeit für die Korrektur aller Arbeiten durch $k$ Lehrkräfte
$$
t(k) = \frac{n \cdot (q+p)}{k}
$$
Für den Speedup gilt dann:
$$
S(k) = \frac{np}{\frac{n \cdot (q+p)}{k} } = \frac{k}{1 + \frac{q}{p}}
$$
Solange $q << p$ ist, nähert sich der Speedup dem Idealwert von k.

Ist diese Bedingung nicht erfüllt, ist die Beschleunigung geringer.
Wenn zum Beispiel die Zeit für die Korrektur einer Klausur 10 Minuten beträgt und die Zeit für das Abholen und Rücksenden einer Klausur 2,5 Minuten, dann ist die Beschleunigung $0,8k$, was einem Effizienzverlust von 20 % entspricht.
Normalerweise hängt $q$ von $k$ ab und steigt mit $k$.
Der Hauptgrund dafür ist, dass eine einzige Prüfungsleitung zu viele Lehrkräfte betreuen muss und jeweils nur eine Lehrkraft betreuen kann.
Mit anderen Worten, es gibt einen Wettbewerb um eine gemeinsam genutzte Ressource, der zur Bildung von Warteschlangen und zu einer Verlängerung der Bearbeitungszeit führt.
Wenn $m$ die Zeit für das Holen und Zurückgeben einer einzelnen Klausur ist und $q = mk$, dann gilt für den minimalen Speedup:
$$
S(k) = \frac{k}{1 + \frac{mk}{p}} = \frac{1}{\frac{1}{k}+\frac{m}{p}}
$$

Für große $k$ geht dies gegen $\frac{p}{m}$.

Noch eine Anmerkung zum Schluss: Auch wenn die einzelnen Aufgaben, die Verteilt werden müssen, unterschiedlich lang sind, kann eine statische Verteilung am effektivsten sein, nämlich genau dann, wenn sie die Laufzeiten der einzelnen Aufgaben insgesamt ausgleichen.

### Parallelität mit Task-Graphen

:::{figure} Bilder/Task2.png
:figclass: margin
:label: fig:task1

Task-Graph, wenn keine Abhängigkeiten zwischen den Aufgaben bestehen
:::

Bislang sind wir bei der Entwicklung von Methoden zur Zuweisung von Aufgaben an Lehrkräfte von folgenden Annahmen ausgegangen
1. Die Antwort auf eine Frage ist unabhängig von den Antworten auf andere Fragen.
2. Die Lehrkräfte müssen nicht oder sehr wenig interagieren.
3. Für die Bewertung aller Klausuren werden dieselben Anweisungen verwendet.
   Mit anderen Worten: Die Klausuren sind für dasselbe Fach.

Im Allgemeinen besteht eine Arbeit oft aus Aufgaben, die miteinander verbunden sind.
Einige Aufgaben können gleichzeitig und unabhängig voneinander erledigt werden, während andere auf den Abschluss früherer Aufgaben warten müssen.
Im Beispiel der Benotung, das wir besprochen haben, kann die Antwort auf eine Frage von den Antworten auf frühere Fragen abhängen.

Die Beziehungen zwischen den verschiedenen Aufgaben eines Jobs lassen sich grafisch in Form eines Aufgabendiagramms, engl.
Task-Graph, darstellen.
In diesem Diagramm stellen Kreise Aufgaben dar, in unserem Beispiel also Aufgaben, die bewertet werden sollen.
Eine Linie mit einem Pfeil, die zwei Kreise verbindet, zeigt die Abhängigkeit der Aufgaben.
Die Richtung des Pfeils zeigt den Vorrang an.
Eine Aufgabe an der Spitze eines Pfeils kann erst dann bearbeitet werden, wenn alle Aufgaben, von denen Pfeile auf die Aufgabe verweisen, erledigt sind.

:::{figure} Bilder/Task1.png
:figclass: margin
:label: fig:task2

Task-Graph, wenn die linear voneinander abhängig sind
:::

Wenn die Klausur so beschaffen ist, dass die Antworten auf die vier Fragen unabhängig voneinander sind, können die Antworten auf die vier Fragen in beliebiger Reihenfolge bearbeitet werden.
Wenn die Bewertung der Antwort auf die Frage $D_i$ als $A_i$ bezeichnet wird, kann der Task-Graph für diesen Fall wie in Abbildung {ref}`fig:task1` dargestellt werden.
Wenn die Aufgabenstellung so beschaffen ist, dass die Antwort auf die Frage $F_{i+1}$ von der Antwort auf $F_i$ abhängt ($i = 1, 2, 3, 4$), dann kann $F_{i+1}$ nicht bearbeitet werden, solange die Antwort auf $F_i$ nicht bearbeitet ist ($A_i$).
Der Task-Graph für diesen Fall ist in Abbildung {ref}`fig:task2` dargestellt.
Wenn die Aufgabenstellung so beschaffen ist, dass $F_3$ von $F_1$ und $F_4$ von $F_1$ und $F_2$ abhängt, dann kann der Task-Graph für diesen Fall wie in Abbildung {ref}`fig:task3` dargestellt werden.

Wenn die Aufgaben den Lehrkräften zur Bearbeitung in der Pipeline zugewiesen werden sollen (Methode 1), dann kann, wenn die Aufgaben unabhängig sind (Abbildung {ref}`fig:task1`), jede Aufgabe jeder Lehrkraft zugewiesen werden.
Wenn der Task-Graph wie in Abbildung {ref}`fig:task2` oder {ref}`fig:task3` ist, sollte $T_1$ der ersten Lehrkraft, $T_2$ der zweiten Lehrkraft und $T_3$ und $T_4$ den Lehrkräften 3 bzw.
4 zugeordnet werden, die in der Montagelinie (oder Pipeline) neben der Lehrkraft 2 sitzen.

:::{figure} Bilder/Task3.png
:figclass: margin
:label: fig:task3

Task-Graph mit Abhängigkeiten
:::

In den bisher betrachteten Beispielen wurden viele identische Aufträge parallel verarbeitet.
Ein weiterer wichtiger Fall ist ein komplizierter Auftrag, der ein einziges Endprodukt liefert.
Dieser Auftrag kann in separate Aufgaben aufgeteilt werden, die gemeinsam von mehreren Prozessoren schneller erledigt werden.

> **Beispiel: Paralleles Kochen**

Ein einfaches Alltagsbeispiel dieser Art ist das Kochen nach einem vorgegebenen Rezept.
Wir nehmen hier als Beispiel das Rezept für gebratenen chinesischen Gemüsereis.
Das Rezept lässt sich wie folgt beschreiben:

| Task | Beschreibung |
| --- | --- |
| T1 | Reis putzen und waschen |
| T2 | Wasser mit 1 Teelöffel Salz in einem Topf zum Kochen bringen |
| T3 | Reis mit etwas Öl in das kochende Wasser geben und weich kochen (nicht überkochen) |
| T4 | Reis abgießen und abkühlen lassen |
| T5 | Möhren waschen und schaben |
| T6 | Bohnen waschen und in Streifen schneiden |
| T7 | In zwei Gefäßen Wasser mit 1/2 Teelöffel Salz zum Kochen bringen |
| T8 | Möhren und Bohnen getrennt ins kochende Wasser geben und 1 Minute ziehen lassen |
| T9 | Karotten und Bohnen abgießen und abkühlen lassen |
| T10 | Karotten würfeln |
| T11 | Bohnen würfeln |
| T12 | Zwiebeln schälen und in kleine Würfel schneiden |
| T13 | Blumenkohl putzen. In kleine Stücke schneiden |
| T14 | Öl in einer Eisenpfanne erhitzen und Zwiebel- und Blumenkohlwürfel darin 1 Minute braten |
| T15 | Gewürfelte Karotten und Bohnen dazugeben und 2 Minuten braten |
| T16 | Abgekühlten gekochten Reis, gehackte Zwiebeln und Sojasauce dazugeben, umrühren und 5 Minuten lang braten. |

Für diesen gebratenen Gemüsereis gibt es also 16 Aufgaben.
Einige dieser Aufgaben können gleichzeitig ausgeführt werden, während andere nacheinander erledigt werden müssen.
Zum Beispiel die Aufgaben $T_1$, $T_2$, $T_5$, $T_6$, $T_7$, $T_{12}$ und $T_{13}$ können alle gleichzeitig ausgeführt werden, während $T_8$ nicht ausgeführt werden kann, wenn $T_5$, $T_6$ und $T_7$ nicht erledigt sind.
Ein Diagramm, das die Beziehung zwischen den Aufgaben zeigt, ist in Abbildung {ref}`fig:cooktask` dargestellt.

:::{figure} Bilder/Cook_Task.png
:label: fig:cooktask

Task Graph für das Rezept *Chinesischer Gemüsereis*
:::


| Task | Dauer | Task | Dauer |
| --- | --- | --- | --- |
| $T_1$ | 5 | $T_9$ | 10 |
| $T_2$ | 10 | $T_{10}$ | 10 |
| $T_3$ | 15 | $T_{11}$ | 10 |
| $T_4$ | 10 | $T_{12}$ | 15 |
| $T_5$ | 5 | $T_{13}$ | 12 |
| $T_6$ | 10 | $T_{14}$ | 4 |
| $T_7$ | 8 | $T_{15}$ | 2 |
| $T_8$ | 1 | $T_{16}$ | 5 |

*Dauer der einzelnen Tasks für chinesischen Gemüsereis*
(tab:Tasks)=

Angenommen, dieses Gericht muss für 50 Personen zubereitet werden und vier Köche und Köchinnen arbeiten zusammen.
Die Aufgaben müssen den Köchen so zugewiesen werden, dass sie gleichzeitig arbeiten und sich synchronisieren können, ohne die Arbeit zu unterbrechen.
Die Zeit, die für jede Aufgabe benötigt wird, ist in Tabelle {ref}`tab:Tasks` angegeben.

Anhand dieser Zeitangaben wird mit dem unten beschriebenen Verfahren eine Aufgabenzuweisung für jeden Koch und jede Köchin erstellt.
Diese ist in Abbildung {ref}`fig:cooksched` dargestellt.
Durch die Abhängigkeiten sind einige Köchinnen gezwungen, eine Zeit lang untätig zu sein.
In diesem Zeitplan haben wir versucht, die Fertigstellungszeit des Auftrags zu minimieren, aber es ist nicht der beste Zeitplan.
Diesen zu finden ist eine NP-vollständige Aufgabe!
Wir haben auch nicht versucht, die Belastung der Köche und Köchinnen auszugleichen.
Sie können gerne ihren Einfallsreichtum nutzen und einen besseren Zeitplan finden.
Die minimal mögliche Fertigstellungszeit erfordert, dass $T_2$, $T_3$, $T_4$ und $T_{16}$ nacheinander durchgeführt werden.
Diese benötigen 40 Zeiteinheiten.
Der Zeitplan in Abbildung {ref}`fig:cooksched` benötigt 45 Einheiten.
Wenn es keine Abhängigkeiten zwischen den Tasks gäbe und alle 4 Köche und Köchinnen gleichzeitig arbeiten würden, wäre die Mindestzeit $(T_1 + T_2 + .
... + T_{16})/4 = 132/4 = 33$ Minuten

:::{figure} Bilder/cooksched.png
:label: fig:cooksched

Möglicher Schedule für das Rezept  *Chinesischer Gemüsereis*
:::

> **Verfahren zur Verteilung der Aufgaben**

Folgendes Verfahren wurde für die Zuweisung der Aufgaben an die Köchinnen und Köche verwendet:


1. **Schritt 1:** Finde die Aufgaben, die in Ebene eins parallel ausgeführt werden können.
   Addiere die Dauer dieser zusammen.
   In unserem Beispiel ist es die Summe der Zeiten für die Aufgaben $1, 2, 5, 6, 7, 12, 13 = 65$ Minuten.
   Da es vier Köche oder Köchinnen gibt, teilen Sie die Arbeit so auf, dass jeder Koch Aufgaben für etwa $65/4 = 16$ Minuten zugewiesen bekommt.
   Hier sehen wir schon das erste Problem: Ganz wird dies nicht aufgehen.
   Die auf dieser Logik basierende Zuordnung lautet:
   - Koch 1 $\Rightarrow (T_1, T_2)$ (15 Minuten)
   - Köchin 2 $\Rightarrow (T_5, T_6)$ (15 Minuten)
   - Koch 3 $\Rightarrow (T_7, T_{13})$ (20 Minuten)
   - Köchin 4 $\Rightarrow (T_{12})$ (15 Minuten)
2. **Schritt 2:** Finden Sie Aufgaben, die in Stufe 2 ausgeführt werden können, wenn alle Aufgaben aus dem ersten Schritt ausgeführt sind.
   Diese lauten $T_3$, $T_8$ und $T_{14}$.
   Es gibt 4 Köche und Köchinnen.
   Außerdem kann $T_{14}$ erst beginnen, wenn $T_{12}$ und $T_{13}$ abgeschlossen sind.
   $T_{13}$ wird aber, im Gegensatz zu den anderen Aufgaben, erst zu $t=20$ fertig sein, wenn Koch 3 fertig ist.
   Wir ordnen also zu:
   - Koch 1 $\Rightarrow T_3$
   - Köchin 2 $\Rightarrow T_8$
   - Koch 3 $\Rightarrow T_{14}$
   - Köchin 4 $\Rightarrow$ keine Aufgabe

   Am Ende dieses Schrittes hat Koch 1 30 Minuten lang gearbeitet, Köchin 2 16 Minuten und Koch 3 19 Minuten.
3. **Schritt 3:** Die Aufgaben, die als nächstes parallel ausgeführt werden können, sind $T_4$ und $T_9$.
   $T_4$ muss auf $T_3$ folgen und $T_9$ muss auf $T_8$ folgen.
   Wir ordnen also zu:
   - Koch 1 $\Rightarrow T_4$
   - Köchin 2 $\Rightarrow T_9$
4. **Schritt 4:** Die nächsten Aufgaben, die zugewiesen werden können, sind $T_{10}$ und $T_{11}$, die jeweils 10 Minuten dauern.
   Sie folgen auf den Abschluss von $T_9$.
   Die Zuordnungen sind:
   - Köchin 2 $\Rightarrow T_{10}$
   - Köchin 4 $\Rightarrow T_{11}$

   Köchin 4 kann jedoch erst mit $T_{11}$ beginnen, wenn Köchin 2 $T_9$ abgeschlossen hat.
5. **Schritt 5:** In der nächsten Stufe kann nur $T_{15}$ zugewiesen werden, da dieser nach der Fertigstellung von $T_{10}$ und $T_{11}$ erfolgen muss.
   Diese Aufgabe kann Köchin 2 zugewiesen werden.
6. **Schritt 6:** Jetzt ist nur noch $T_{16}$ übrig.
   Dieser kann erst beginnen, wenn $T_4$, $T_{15}$ und $T_{14}$ abgeschlossen sind.

Aus Abbildung {ref}`fig:cooksched` geht hervor, dass $T_4$ als letztes fertiggestellt wird.
Daher wird $T_{16}$ dem Koch 1 zugeordnet.

Das Vorgehen hier ist nicht sehr systematisch.
Im Kurs *Advanced Parallel Computing* werden einige Methoden vorgestellt, um solche Task Graphen etwas systematischer auf verschiedene Ausführungseinheiten verteilen.

Sie werden sich jetzt vielleicht fragen, was das Benoten von Klausuren und das chinesische Kochen mit paralleler Datenverarbeitung zu tun haben.
Diese beiden Beispiele veranschaulichen Task Graphen und wichtige Arten von Problemen, die bei der Programmierung von Programmen auftreten können, bei denen die Parallelität ausgenutzt werden kann.
Wenn eine große Anzahl ähnlicher Datensätze mit identischen Verarbeitungsregeln verarbeitet werden sollen, wären die für die Bewertung von Klausuren beschriebenen Parallelverarbeitungsmethoden geeignet.
Solche Probleme werden auch als *embarrassingly parallel* bezeichnet.

Andererseits hat das Kochproblem Zwänge, die eine serielle Verarbeitung einiger Aufgaben erzwingen, da sie auf die Fertigstellung anderer Aufgaben warten müssen.

Neben den hier vorgestellten Methoden gibt es noch eine Reihe mehr von Methoden, die verwendet werden.
Auch Mischungen aus den vorgestellten Methoden werden in der Praxis verwendet.

:::{exercise} Selbsttestaufgabe 3
Gegeben sei folgende Gleichung:
$$
  a = sin(x^2y) + cos(xy^2)+exp(xy^2)
  $$
Erstellen sie einen Task-Graph für diese Berechnung.
Dabei kann pro Task jeweils eine Multiplikation oder eine Funktion (e.g. exp) ausgeführt werden.
Additionen können in einem Task zusammengefasst werden.
:::

## Parallele Programmiermodelle
Bevor wir mit dem *praktischen* parallelen Programmieren beginnen, wollen wir uns mit ein paar Modellen beschäftigen, welche verwendet werden, um einen (parallelen) Algorithmus zu bewerten, unabhängig von der Implementierung in einer bestimmten Programmiersprache oder der Verwendung eines bestimmten Computersystems.
Um nützlich zu sein, muss ein solches Modell von vielen Details eines bestimmten Computersystems abstrahieren und gleichzeitig die Eigenschaften, die einen größeren Einfluss auf die Ausführungszeit haben, berücksichtigen.

:::{figure} Bilder/pram1.png
:figclass: margin
:label: fig:pram1

Das PRAM-Modell
:::

### Das PRAM-Modell
Bevor wir uns ein paralleles Modell ansehen, beginnen wir zunächst einmal bei einem Modell für einen seriellen Computer.
RAM steht dabei für *Random Access Maschine*.
Das *RAM-Modell* einer Maschine mit wahlfreiem Zugriff auf den Hauptspeicher fasst die wesentlichen Merkmale traditioneller serieller Computer zusammen.
Das RAM-Modell besteht aus einem einzelnen Prozessor und einem Speicher mit ausreichender (quasi unendlicher) Kapazität; auf jede Speicherstelle kann auf zufällige (direkte) Weise zugegriffen werden.
In jedem Zeitschritt führt der Prozessor eine Anweisung aus, die durch einen seriellen Algorithmus vorgegeben ist.
Es sind Anweisungen für den (lesenden oder schreibenden) Zugriff auf den Speicher sowie für arithmetische oder logische Operationen vorgesehen.
Das RAM-Modell bietet ein einfaches Modell, das von vielen Details realer Computer abstrahiert, wie z.B.
einer festen Speichergröße und das Vorhandensein einer Speicherhierarchie mit Caches, komplexen Adressierungsmodi oder mehreren Funktionseinheiten; das RAM-Modell kann jedoch auch zur Laufzeitanalyse von seriellen Algorithmen verwendet werden, um ihr asymptotisches Verhalten zu beschreiben.
Dieses Modell kann nun auf parallele Systeme erweitert werden:

Eine *parallele Random-Access-Maschine (PRAM)* besteht aus einer begrenzten Menge von identischen Prozessoren ${P_1,\cdots, P_n}$, die durch einen globalen Taktgeber gesteuert werden.

Jeder Prozessor ist eine Random-Access-Maschine, die auf den gemeinsamen Speicher zugreifen kann, um Daten zu lesen und zu schreiben.
Zusätzlich kann der Prozessor noch auf einen lokalen oder privaten Speicher zugreifen, um private Daten zu speichern und zu lesen.
Jeder Prozessor kann auf jede Stelle im gemeinsamen Speicher zugreifen.
Ein Zugriff erfolgt in einer gemeinsamen Zeiteinheit, welcher der Zeit entspricht, die für eine arithmetische Operation benötigt wird.

Es gibt keine direkte Verbindung zwischen den Prozessoren.
Stattdessen kann die Kommunikation nur über den gemeinsamen Speicher erfolgen.
Alle Prozessoren führen das gleiche Programm synchron aus.

Die PRAM führt einen Rechenschritt nach dem anderen aus.
Das heißt, in jedem Schritt führt jeder Prozessor die folgenden drei Schritte aus:
1. Liest Daten aus dem gemeinsamen Speicher oder seinem privaten Speicher (Lesephase).
2. Führt eine lokale Berechnung durch.
3. Schreibt ein Ergebnis zurück in den gemeinsamen Speicher oder in seinen privaten Speicher (Schreibphase).

Da jeder Prozessor auf jede beliebige Stelle des gemeinsamen Speichers zugreifen kann, können Speicherzugriffskonflikte auftreten, wenn mehrere Prozessoren gleichzeitig auf dieselbe Speicherstelle zugreifen.
Solche Konflikte können sowohl in der Lese- als auch in der Schreibphase eines Berechnungsschritts auftreten.
Je nachdem, wie diese Lese- und Schreibkonflikte behandelt werden, sind verschiedene PRAM-Modelle definiert.
Schematisch ist die Aufteilung in Abbildung {ref}`fig:pram2` dargestellt.

:::{figure} Bilder/pram2.png
:figclass: margin
:label: fig:pram2

Die Unterteilung des PRAM-Modells
:::

- Das EREW-PRAM-Modell,  exklusives Lesen, exklusives Schreiben (exclusive read, exclusive write), verbietet gleichzeitige Lesezugriffe sowie gleichzeitige Schreibzugriffe auf dieselbe Speicherstelle durch mehr als einen Prozessor.
  Daher muss jeder Prozessor in jedem Schritt von einem anderen Speicherplatz lesen und in einen anderen Speicherplatz schreiben wie die anderen Prozessoren.
- Das CREW-PRAM-Modell (gleichzeitiges Lesen, exklusives Schreiben, concurrent read, exclusive write) ermöglicht gleichzeitige Lesezugriffe durch mehrere Prozessoren auf denselben Speicherplatz im selben Schritt.
  Gleichzeitige Schreibzugriffe innerhalb desselben Schritts sind jedoch verboten.
- Das CRCW-PRAM-Modell (gleichzeitiges Lesen, gleichzeitiges Schreiben, concurrent read, concurrent write) (CRCW) erlaubt gleichzeitige Lese- und Schreibzugriffe innerhalb desselben Schritts.

Die meisten Algorithmen werden zunächst für das CREW-Modell definiert.
Ein ERCW Modell, was denkbar ist, wird nicht weiter betrachtet.

Wenn gleichzeitige Schreibzugriffe wie beim CRCW-PRAM-Modell erlaubt sind, müssen Schreibkonflikte aufgelöst werden, wenn mehrere Prozesse im selben Zeitschritt an dieselbe Stelle schreiben.
Die verschiedenen vorgeschlagenen Auflösungsverfahren sind:
- Das gemeinsame Modell (common Modell) erfordert, dass alle Prozessoren, die gleichzeitig auf einen gemeinsamen Speicherplatz schreiben, denselben Wert schreiben.
- Das Arbitrary-Modell erlaubt es jedem Prozessor, einen beliebigen Wert zu schreiben.
  Wenn mehrere Prozessoren gleichzeitig an dieselbe Stelle schreiben, wird ein willkürlich/zufällig gewählter Wert angenommen.
- Das Prioritätsmodell weist den Prozessoren Prioritäten zu.
  Im Falle gleichzeitiger Schreibvorgänge erhält der Prozessor mit der höchsten Priorität den Zuschlag.
- Das Kombinationsmodell geht davon aus, dass die Werte, die gleichzeitig in denselben Speicherplatz geschrieben  werden, durch Aufsummieren kombiniert werden.

Im PRAM-Modell sind die Kosten eines Algorithmus definiert als die Anzahl der PRAM-Schritte, die für die Ausführung eines Algorithmus durchgeführt werden müssen.
Wie bereits beschrieben, besteht jeder Schritt aus einer Lesephase, einer lokalen Berechnung und einer Schreibphase.
In der Regel werden die Kosten als asymptotische Ausführungszeit in Bezug auf die Größe der Eingabedaten angegeben.

Die Varianten des PRAM-Modells unterscheiden sich in der Rechenleistung.
Informell ist ein PRAM-Modell leistungsfähiger, wenn es die Entwicklung schnellerer Algorithmen zur Lösung ausgewählter Probleme bei vergleichsweise geringeren Einschränkungen ermöglicht, die bei der Ausführung der Algorithmen eingehalten werden müssen.

Unter diesem Gesichtspunkt können PRAM-Modelle in Bezug auf die zunehmende Rechenleistung wie folgt geordnet werden:

EREW $\Rightarrow$ CREW $\Rightarrow$ gemeinsame CRCW $\Rightarrow$ beliebige CRCW $\Rightarrow$ vorrangige CRCW $\Rightarrow$ kombinierte CRCW

Jeder Algorithmus, der in einer EREW Maschine läuft, läuft auch in einer CREW Maschine; ein Algorithmus, der in einer CREW läuft, läuft auch in einem gemeinsamen CRCW, usw.

Eine theoretische Laufzeitanalyse auf der Grundlage des PRAM-Modells liefert nützliche Informationen über das asymptotische Verhalten von parallelen Algorithmen.
Allerdings hat das PRAM-Modell auch seine Grenzen hinsichtlich einer realistischen Darstellung von Anwendungsprogrammen auf realen parallelen Maschinen.
Einige Gründe dafür sind die folgenden Annahmen und Vereinfachungen:
- Jeder Prozessor kann auf jede Stelle im gemeinsamen Speicher in einer Zeiteinheit zugreifen.
  Reale parallele Maschinen bieten keinen Speicherzugriff in einer Zeiteinheit.
  Es gibt große Schwankungen in der Speicherzugriffszeit.
  Zugriffe auf einen globalen Speicher oder auf den lokalen Speicher anderer Prozessoren sind in der Regel viel langsamer als Zugriffe auf den lokalen Speicher des zugreifenden Prozessors.
- Echte parallele Maschinen verwenden eine Speicherhierarchie mit mehreren Ebenen von Caches mit unterschiedlichen Zugriffszeiten.
  Dies kann nicht mit dem PRAM-Modell modelliert werden.
  Daher kann das PRAM-Modell nicht verwendet werden, um das Lokalitätsverhalten der Speicherzugriffe eines parallelen Anwendungsprogramms zu bewerten.
- Synchrone Ausführung der Prozessoren.
- Abwesenheit von Kollisionen, wenn mehrere Prozessoren gleichzeitig auf den gemeinsamen Speicher zugreifen.

Aufgrund dieser Strukturen wurden mehrere Erweiterungen des ursprünglichen PRAM-Modells vorgeschlagen, auf die wir hier jedoch nicht weiter eingehen werden.

**Beispiel: Summe von zwei Vektoren:**
Als erstes Beispiel für einen PRAM-Algorithmus wollen wir die Summe von zwei Vektoren $a$ und $b$, also $a+b=c$ betrachten.
Der Algorithmus kann auf EREW-PRAM Machinen ausgeführt werden und funktioniert daher auch auf allen anderen Modellen.
Die Vektoren haben eine Länge von $n$ und sind als eindimensionale Arrays im gemeinsamen Speicher gespeichert.
Wir beschreiben einen PRAM-Algorithmus, indem wir das einzelne Programm angeben, das von allen $p$ parallelen Prozessoren ausgeführt wird.
Dabei gibt es die Variable $i$, welche die Prozessor-ID bezeichnet und bei jedem Prozessor einen anderen Wert zwischen $1\leq i \leq p$ annimmt.
Damit die Problemgröße und die Anzahl der Prozessoren unabhängig voneinander variieren können, verallgemeinern wir das Programm wie in Algorithmus 1 gezeigt:

:::{prf:algorithm} Vektoraddition in PRAM
:label: euclid

**Eingabe:** Vektoren a[1..n] und w[1..n] im geteilten Speicher

**Ausgabe:** Vektor z[1..n]

1. **local integer** h
2. **for** $h = 1$ to $\lceil n/p \rceil $ **do**
3. &emsp;&emsp;**if** $(h-1)p+i \leq n$ **then**
4. &emsp;&emsp;&emsp;&emsp;$z[(h-1)p+i] \gets a[(h-1)p+i]+w[(h-1)p+i]$
5. &emsp;&emsp;**end if**
6. **end for**
:::

Um die Darstellung von PRAM-Programmen zu vereinfachen, gehen wir davon aus, dass jeder Prozessor über einen lokalen Speicher oder einen bestimmten Teil des gemeinsamen Speichers verfügt, in dem private Variablen wie $h$ und $i$ gespeichert werden können.
In der Regel gehen wir davon aus, dass sich Parameter wie $n$ und $p$ ebenfalls in diesem Speicher befinden.
Unter dieser Annahme, sind alle Verweise auf den gemeinsamen Speicher in Algorithmus 1 exklusiv, und der Algorithmus benötigt nur einen EREW PRAM.

Algorithmus 1 benötigt etwa $n/p$ Schritte zur Ausführung, sodass die parallele Ausführungszeit $Tc(n,p)=O(n/p)$ ist.

Das einfache PRAM-Modell ist unübersichtlich und schwerfällig, und alles andere als triviale Algorithmen in diesem Modell zu schreiben, ist sehr komplex und hilft wenig beim Verständnis der Schwierigkeiten.
Wir werden daher zu einer äquivalenten, aber höheren Abstraktion, dem Work-Time (WT) Paradigma, wechseln, um von diesen Details unabhängig zu sein.
**Das Work-Time-Paradigma**
Im PRAM-Modell werden Algorithmen als ein Programm dargestellt, welches von allen Prozessoren ausgeführt werden soll.
In jedem Schritt wird eine Operation gleichzeitig von allen aktiven Prozessoren ausgeführt.
Dabei wird explizit angegeben, wie die Operationen auf die Prozesse aufgeteilt werden.
Im sogenannten Work-Time-Modell (WT-Modell) kann jeder Schritt eine beliebige Anzahl von gleichzeitig auszuführenden Operationen enthalten, und die Aufteilung dieser Operationen auf die Prozessoren wird implizit angenommen.
Wir verwenden hier das **for all**-Konstrukt, um solche gleichzeitigen Operationen zu kennzeichnen.

Wir verzichten dabei auf die explizite Erwähnung der Prozessor-ID und der Anzahl der Prozessoren.
Das **for all**-Konstrukt ist in der Tat das einzige Konstrukt, das einen WT-Algorithmus von einem seriellen Algorithmus unterscheidet.

Wir wollen uns einen zweiten parallelen Algorithmus ansehen, der auch auf allen Arten von PRAM-Maschinen richtig ist.
Gegeben sei eine Sequenz $a$ mit $n= 2^k$ Elementen eines beliebigen Datentyps $T$.
Dazu gibt es eine Operation $\bigoplus, T\times T \rightarrow T$.
Diese Operation ist assoziativ, es gilt also ($a \bigoplus b )\bigoplus c = a \bigoplus (b \bigoplus c)$, für alle Elemente $a, b$ und $c$.
Beispiele für solche Operationen sind zum Beispiel die Addition oder die Multiplikation.
Wir wollen nun $S=\bigoplus_{i=1}^{n}= a_1 \bigoplus a_2 \bigoplus \cdots$ berechnen.
Die Sequenz $a$ und das Ergebnis stehen im geteilten Speicher.
Diese Operation nennt sich *Reduktion*, wir haben diese Operation auch schon im ersten Kapitel kennengelernt.

:::{prf:algorithm} Reduktion
:label: reduce

**Eingabe:** Sequenz von a mit $n=2^k$ Elementen vom Typ T

**Ausgabe:** $S=\bigoplus_{i=1}^{n}a_i $

1. T $B[1 \cdots n ]$
2. d = n
3. **for all** $1\leq i \leq d$ **do**
4. &emsp;&emsp;$B[i] \gets a_i$
5. **end for**
6. **for** $h=1 \text{ to } k$ **do**
7. &emsp;&emsp;$d = \frac{d}{2}$
8. &emsp;&emsp;**for all** $ 1\leq i \leq d$ **do**
9. &emsp;&emsp;&emsp;&emsp;$B[i] \gets B[2i-1]\bigoplus B[2i]$
10. &emsp;&emsp;**end for**
11. **end for**
12. $S \gets B[1]$
:::

Das WT-Programm ist eine Beschreibung des Algorithmus auf hoher Ebene, es gibt keine Verweise auf Prozessor-IDs und es wird nicht beschrieben, wie die Arbeit auf die Prozessoren verteilt wird.

Es gibt sowohl serielle als auch gleichzeitige Operationen.
Insbesondere die letzte Zuweisung in Zeile 12 wird von einem einzigen Prozessor ausgeführt (da sie nicht in einem **for-all**-Konstrukt enthalten ist), und die Schleife in Zeile 6 ist eine serielle for-Schleife.

Das PRAM-Modell wird vor allen Dingen verwendet, um eine theoretische Grundlage für Algorithmen zu schaffen und obere und untere Grenzen für die Skalierbarkeit festzulegen.
So wird bei unserem Beispiel mit der Reduktion schnell klar, dass mehr als $n/2$ Prozessoren keinen Gewinn mehr bringen können, da sie keine Arbeit mehr bekommen würden.
In der Praxis werden diese Algorithmen dann häufig anders umgesetzt, wie sie in den Kapiteln über OpenMP und MPI sehen werden.

:::{exercise} Selbsttestaufgabe 4
Bei zwei quadratischen Matrizen A und B der Dimensionen $n \times n$ ist das Produkt $C = AB$ eine Matrix der Dimension $n\times n$, für die gilt:

$$
C[i, j] = \sum_{k=1}^{n} A[i, k]\,B[k, j], \quad 1 \leq i \leq n,\ 1 \leq j \leq n.
$$

Die Berechnung der Matrix C auf dem CREW-PRAM-Modell ist recht einfach, da beide Matrizen A und B zunächst im gemeinsamen Speicher abgelegt sind und auf ihre Einträge jeweils innerhalb eines einzigen Taktzyklus zufällig zugegriffen werden kann.
Drücken Sie den Algorithmus für die CREW-PRAM-Architektur im WT-Paradigma aus!

**Hinweis**: Berechnen sie zunächst ein Produkt $Y[i,j,l] = A[i,l] \cdot B[l,j]$ parallel und verwenden sie dann, im nächsten Schritt, den bekannten Reduktions-Algorithmus, um das Ergebnis für C[i,j] zu berechnen!
Wir gehen dabei davon aus, dass $n=2^k$ ist.

Warum ist dieser Algorithmus nicht für eine EREW-Architektur geeignet?
:::

:::{figure} Bilder/ring.png
:figclass: margin
:label: fig:ring

Ring-Topologie
:::

### Netzwerkmodelle
Das PRAM-Modell wird verwendet, um parallele Programme zu beschreiben, die einen gemeinsamen Speicher haben.
Wenn wir jedoch Cluster betrachten, haben wir keinen gemeinsamen Speicher mehr.
Hier müssen wir das Verbindungsnetzwerk betrachten.

:::{figure} Bilder/ring_with_nic.png
:figclass: margin
:label: fig:ring2

Ring-Topologie mit NIC
:::

Die einfachste Struktur einer solchen Verbindung ist ein Ring, wie in Abbildung {ref}`fig:ring` dargestellt.
Man beachte, dass jeder Rechner über eine Netzwerkschnittstelleneinheit (NIC, Network Interface Card) mit einem bidirektionalen Switch verbunden ist.
Die Daten können in beide Richtungen durch den Switch fließen.
Beispielsweise kann Rechner 1 Daten an Rechner 2 senden oder Rechner 2 kann Daten an Rechner 1 senden.
Anders als bei einem Bus können Paare gleichzeitig miteinander kommunizieren.
Während z.B.
Rechner 2 Daten an Rechner 3 sendet, kann Rechner 1 Daten von Rechner 0 empfangen.
Rechner, die wir im folgenden auch als Knoten bezeichnen werden, die über ein solches Verbindungsnetz verbunden sind, lösen Probleme durch den Austausch von Nachrichten über die NICs.
Netzwerke sind durch vier Parameter gekennzeichnet:

1. Die Gesamtbandbreite des Netzes, d.h.
   Bytes/Sekunde, die das Netzwerk unterstützen kann.
   Dies ist der beste Fall, wenn alle Knoten gleichzeitig Daten übertragen.
   Für einen Ring mit $n$ Knoten, mit individueller Link-Bandbreite $B$, ist die Gesamtbandbreite $nB$.
2. Die Bisektionsbandbreite wird bestimmt, indem man sich einen Schnitt vorstellt, der das Netz in zwei (gleiche) Teile teilt und die Bandbreite der Verbindungen über den Schnitt hinweg ermittelt.
   Für den Fall eines Rings mit $n$ Knoten ist sie $2B$ und so unabhängig von $n$.
3. Die längste Verbindung zwischen zwei Knoten.
   Diese gibt an, was der größte Abstand (wie viele Knoten durchlaufen werden müssen) zwischen zwei Knoten ist.
   Für den Ring ist dies $n/2$.
4. Die Anzahl der Ports, die jeder Netzwerk-Switch hat.
   Im Falle eines Rings ist sie 2, wenn man die Verbindung zwischen dem NIC und der Rechnereinheit nicht mit zählt.

:::{figure} Bilder/mesh.png
:figclass: margin
:label: fig:2dgitter

2D-Gitter
:::

Die ersten drei Parameter geben einen Hinweis auf die Leistung des Verbindungsnetzes, da sie angeben, wie schnell Daten übertragen werden können.
Der letzte Parameter ist proportional zu den Kosten der Switches und Verbindungen, aus denen das Netzwerk besteht.

:::{figure} Bilder/Torus_1.png
:figclass: margin
:label: fig:2dtorus

2D-Torus
:::

Es gibt eine große Anzahl von Vorschlägen für solche Verbindungsnetze.
Wir werden zwei davon betrachten, die sehr beliebt sind.
Das erste ist ein sogenanntes 2D-Gitter.
Es ist in Abbildung {ref}`fig:2dgitter` dargestellt.
Man beachte, dass alle Knoten in einer Ebene liegen und die nächsten Nachbarn miteinander verbunden sind.
Dieses Netz ist einfach zu konstruieren.
Für ein 2D-Gitter wird die Gesamtbandbreite berechnet, indem man bedenkt, dass es in einem System mit $n$ Prozessoren $\sqrt{n}$ Zeilen und $\sqrt{n}$ Spalten gibt.
Jede Zeile hat $\sqrt{n}-1$ Links, und es gibt $\sqrt{n}$ Zeilen.
Analog dazu gibt es $\sqrt{n}$ Spalten und $\sqrt{n}-1$ Verbindungen pro Spalte.
Die Bandbreite jeder Verbindung ist $B$, also ist die Gesamtbandbreite $2 \cdot \sqrt{n} \cdot (\sqrt{n}-1) B$.
Die Bisektionsbandbreite ist $\sqrt{n} B$.
Der größte Abstand zwischen zwei Punkten ist $2 \cdot (\sqrt{n}-1)$.
Die Anzahl der Ports pro Switch ist zwischen 2 und 4.

Eine Variante des 2D-Gitters ist ein 2D-Torus (Abbildung {ref}`fig:2dtorus`), bei dem die Knoten an den Rändern des Gitters ebenfalls durch Links verbunden sind.
Beachten Sie, dass es sich um ein symmetrischeres Netz handelt.
Der Nachteil ist, dass das Netz nicht planar ist.
Der Torus mit $n$ Knoten hat eine Gesamtbandbreite von $2nB$, die Bisektionsbandbreite beträgt $2\sqrt{n}B$ und die Anzahl der Verbindungen ist $2n$.
Die Anzahl der Ports pro Switch ist einheitlich 4 für alle Switches im Torus.
Der längste Abstand zwischen zwei Knoten ist $\sqrt{n}-1$, wenn $\sqrt{n}$ ungerade ist, sonst $\sqrt{n}$

:::{figure} Bilder/8cube.png
:figclass: margin
:label: fig:8cube

3-D Hyperwürfel
:::

Ein weiteres beliebtes Verbindungsnetz ist der N-Würfel oder Hyperwürfel, engl.
Hypercube.
Ein N-Würfel verbindet $2^N$ Knoten miteinander, einen an jeder Ecke des Würfels.
Ein 3-dimensionaler Würfel (oder 3-cube) hat 8 Knoten und ist in Abbildung {ref}`fig:8cube` dargestellt.
Wenn die entsprechenden Ecken von zwei 3-dimensionalen Würfeln miteinander verbunden werden, entsteht ein 4-d Würfel mit 16 Ecken, dargestellt in Abbildung {ref}`fig:16cube`.
Man beachte die Adressbezeichnungen der Knoten in Binär-Darstellung.
Die Adressbezeichnungen von Nachbarn (d.h.
von Knoten, die durch einen einzigen Link verbunden sind) unterscheiden sich nur in einer Bitposition.
Somit kann das Routing von Nachrichten zwischen Knoten methodisch erfolgen, in dem immer ein Bit nach dem anderen dem Ziel angepasst wird.
Ein weiterer interessanter Aspekt einer Hypercube-Verbindung ist, dass die maximale Anzahl der Verbindungen, die von einem Knoten zu einem anderen Knoten in einem n-Knoten-Hypercube durchlaufen werden müssen, $\log_2{n}$ ist, wobei $n = 2^N$.
In einem 4er-Würfel beträgt die maximale Anzahl von Hops (d.h. die Anzahl der zu überwindenden Verbindungen) also 4.
Ein Hyperwürfel ist eine reichhaltige Verbindungsstruktur mit vielen guten theoretischen Eigenschaften und ermöglicht daher die Abbildung vieler anderer Verbindungsstrukturen.

:::{figure} Bilder/16cube.png
:figclass: margin
:label: fig:16cube

4-D Hyperwürfel
:::

Die gesamte aggregierte Bandbreite eines N-dimensionalen Hyperwürfels mit $n = 2^N$ Knoten ist $B(n \log_2{n})/2$.
Bei einem Hyperwürfel mit 16 Knoten beträgt die Gesamtbandbreite also $32B$.
Die Bisektionsbandbreite eines N-Würfels ist $Bn/2$, denn wenn ein Hyperwürfel halbiert wird, werden $(n/2)$ Verbindungen gekappt.
Die gesamte Anzahl von Anschlüssen pro Switch ist $\log_2{n}$.
In Tabelle {ref}`tab:netzwerktypen` sind die Eigenschaften der verschiedenen Netzwerktypen zusammengefasst.

(tab:netzwerktypen)=
**Parameter der verschiedenen Netzwerktypen**


|  | Ring | 2D Grid | 2D Torus | N cube |
| --- | --- | --- | --- | --- |
| Gesamt-bandbreite | $NB$ | $2\sqrt{n}(\sqrt{n}-1)B$ | $2nB$ | $\frac{Bn\log_2{n}}{2}$ |
| Bisektions-bandbreite | $2B$ | $\sqrt{n} B$ | $2\sqrt{n}B$ | Bn/2 |
| (max) Ports<br>pro NIC | 2 | 4 | 4 | $\log_2{n}$ |
| max. Hops | $n/2$ | $2 \cdot (\sqrt{n}-1)$ | $\sqrt{n}-1$<br>für $\sqrt{n}$ ungerade<br>$\sqrt{n}$<br>für $\sqrt{n}$ gerade | $\log_2{n}$ |


:::{exercise} Selbsttestaufgabe 5
Vergleichen Sie die verschiedenen Netzwerktypen für ein System mit 256 Knoten!
:::

## Zusammenfassung

Dieses Kapitel hat die wichtigsten Konzepte zur Parallelisierung und zur modellbasierten Analyse paralleler Algorithmen eingeführt.

**Parallelisierungsmuster:** Drei grundlegende Muster wurden am Beispiel der Klausurkorrektur entwickelt. *Temporäre Parallelität (Pipelining)* teilt einen Auftrag in Stufen auf, die überlappend bearbeitet werden; der Speedup nähert sich der Stufenzahl $k$, wenn die Auftragszahl $n \gg k$. *Datenparallelität* verteilt unabhängige Datensätze gleichmäßig auf $k$ Prozessoren; bei statischer Verteilung kann ungleiche Last die Effizienz senken, bei dynamischer Verteilung übernimmt eine zentrale Koordination die Zuweisung, was aber selbst zum Engpass werden kann. *Task-Graphen* modellieren Abhängigkeiten zwischen Teilaufgaben; der kritische Pfad im Graphen bestimmt die minimal mögliche Laufzeit, und optimales Scheduling ist im Allgemeinen NP-vollständig.

**Das PRAM-Modell** ist ein theoretisches Modell für parallele Shared-Memory-Maschinen. Es unterscheidet drei Varianten je nach Lese-/Schreibberechtigung auf gemeinsame Speicherzellen: EREW (exklusives Lesen und Schreiben), CREW (gleichzeitiges Lesen, exklusives Schreiben) und CRCW (gleichzeitiges Lesen und Schreiben). Das *Work-Time-Paradigma* abstrahiert von expliziten Prozessor-IDs und beschreibt Algorithmen durch ihre Gesamtarbeit $W(n)$ und die Schrittanzahl $S(n)$.

**Netzwerktopologien** bestimmen die Kommunikationsleistung verteilter Systeme. Wichtige Kenngrößen sind Gesamtbandbreite, Bisektionsbandbreite, maximale Hop-Distanz und Ports pro Switch. Der Hyperwürfel bietet mit $O(n \log n)$ Gesamtbandbreite und $\log_2 n$ maximalen Hops die beste Leistung, erkauft durch höhere Verdrahtungskosten; Ring und 2D-Gitter sind günstiger, aber weniger skalierbar.

## Lösungen der Selbsttestaufgaben

:::{figure} Bilder/a1.png
:label: fig:a2

Zeitlicher Verlauf der Korrektur
:::


:::{dropdown} Lösung Selbsttestaufgabe 1
Eine Klausur braucht $2+3+2.5+4 = 11.5$ Minuten.
Wenn eine Person korrigiert, sind das also $11.5 \cdot 1000=11 500$ Minuten.
Wenn wir temporäre Parallelität nehmen, ist die erste Klausur nach 11,5 Minuten fertig, danach wird alle 4 Minuten eine Klausur fertiggestellt.
Es ergibt sich also $11,5+4 \cdot 999 = 4007,5$ Minuten.
Für den Speedup gilt also: $S(4)= \frac{11500}{4007,5} =2,87$ Es gibt zwei Arten von Idle-Zeit: Wenn auf die nächste Klausur zum Korrigieren gewartet wird - und am Ende, wenn die Korrektur lokal abgeschlossen wurde, aber die anderen Prozesse noch nicht fertig sind.

- Lehrkraft 1 ist nach $2 \cdot 1000=2000$ Minuten fertig, hat dann eine Idle-Zeit von $4007,5-2000=2007,5$ Minuten.
- Lehrkraft 2 wartet zunächst 2 Minuten und ist dann nach $(2+3 \cdot 1000) = 3002$ Minuten fertig, wartet dann $4007{,}5-3002=1005{,}5$ Minuten bis alle fertig sind, also insgesamt $1007,5$ Minuten.
- Lehrkraft 3 wartet zunächst 5 Minuten auf die erste Klausur und dann 30 Sekunden auf jede weitere - also insgesamt:
  $4+999 \cdot 0,5 =504,5$ Minuten.
  Sie ist nach $5+2,5 \cdot 1000+0,5 \cdot 999=3004,5$ Minuten fertig (also genau $2,5$ Minuten nach Lehrkraft 2).
  Sie wartet also insgesamt $504,5+4007,5-3004,5 = 1507,5$ Minuten.
- Lehrkraft 4 muss zu Beginn $7,5$ Minuten auf die 1.
  Klausur warten.


Insgesamt ergibt sich also eine Wartezeit von
$2007,5+1007,5+1507,5+7,5= 4530$ Minuten.
:::


:::{dropdown} Lösung Selbsttestaufgabe 2
Bei Datenparallelität brauchen die Lehrer $t(4) = 5 + \frac{11,5 \cdot 1000}{4}=2880$ Minuten.
Damit ergibt sich ein Speedup von $S(4) = 3,99$
:::


:::{dropdown} Lösung Selbsttestaufgabe 3
Eine mögliche Lösung ist in Abbildung {ref}`fig:a3` dargestellt.
:::


:::{figure} Bilder/A3.png
:label: fig:a3

Möglicher Task-Graph
:::


:::{dropdown} Lösung Selbsttestaufgabe 4
Auf der EREW Architektur wäre dieser Algorithmus nicht ohne Probleme möglich, da die Elemente aus A und B von mehreren Prozessoren gleichzeitig gelesen werden müssten.
Hier wäre es zunächst notwendig, die Daten zu verteilen.
:::


:::{prf:algorithm} Matrix-Multiplikation
:label: alg:matrix

**Eingabe:** Matrix A,B $n \times n$

**Ausgabe:** Matrix C, $n \times n $

1. Matrix Y, $n \times n \times n$
2. **for all** $1\leq i,j,l \leq n$ **do**
3. &emsp;&emsp;$Y[i,j,l] = A[i,l] \times B[l,j]$
4. **end for**
5. d = n
6. **for all** $1 \leq i,j \leq n$ **do**
7. &emsp;&emsp;**for** $h=1 \to \log n$ **do**
8. &emsp;&emsp;&emsp;&emsp;$d = \frac{d}{2}$
9. &emsp;&emsp;&emsp;&emsp;**for all** $1\leq l \leq d$ **do**
10. &emsp;&emsp;&emsp;&emsp;&emsp;&emsp;$Y[i,j,l] \gets Y[i,j,2l-1]\bigoplus Y[i,j,2l]$
11. &emsp;&emsp;&emsp;&emsp;**end for**
12. &emsp;&emsp;**end for**
13. **end for**
14. **for all** $1\leq i,j \leq n  $ **do**
15. &emsp;&emsp;$C[i,j] \gets Y[i,j,1]$
16. **end for**
:::


:::{dropdown} Lösung Selbsttestaufgabe 5
Wenn wir die Werte für $n = 256$ berechnen, stellen wir fest, dass die Netzwerkbandbreite des Rings $256B$, des Grids $480B$, Hyperwürfels $1024B$ und des 2D-Torus $512B$.
Die Bisektionsbandbreiten sind $2B$ für den Ring, $16B$ für das Grid, $32B$ für den Torus und $128B$ für den Hyperwürfel.
Im Ring brauchen wir weiterhin 2 Ports pro Switch, bei 2-D Grid und Torus max.
4.
Die Anzahl der Ports/Switches des Hyperwürfels beträgt 8.
Im Ring müssen maximal 128 Hops, im 2-D Grid 30, im 2-D Torus 16 und im Hyperwürfel 8.
Die Anzahl der Verbindungen und Anschlüsse ist proportional zu den Kosten, während die Gesamtbandbreite und die Bisektionsbandbreite proportional zur Leistung sind.
Wir sehen, dass die höhere Leistung des Hyperwürfels mit höheren Kosten verbunden ist
:::

[^1]: Natürlich ist es in diesem Fall möglich, dass die 2.
Lehrkraft bereits mit der Korrektur einer anderen Klausur beginnt, während die 1.
Lehrkraft noch die Aufgabe 1 der ersten Klausur bearbeitet.
Dies würde jedoch einen Overhead für die Organisation erzeugen und ist auch nicht in allen Fällen möglich.
Daher betrachten wir dies hier zunächst nicht weiter.