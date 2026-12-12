

Bittet man ein KI-Modell um eine Zufallszahl zwischen 1 und 30, nennen die meisten

Modelle die 17, und viele Menschen tun es auch. 



Das ist kein Zufall, sondern ein Muster.

Anlass ist ein Experiment aus der Skool-Community KI-Roadmap: Von Claude bis n8n. Die

Frage dahinter: Wenn ein Modell immer dieselbe Zahl wählt, wählt es dann überhaupt?

Warum Menschen die 17 wählen (Quelle: https://www.skool.com/ai-mit-arnie-gratis/experiment?p=e31c9c99 )



Menschen sind schlechte Zufallsgeneratoren. Sie schließen unbewusst Zahlen aus, die

sich „nicht zufällig“ anfühlen:





Ränder wie 1, 2, 29 und 30 wirken zu offensichtlich.



Runde Zahlen und Vielfache von 5 wirken ausgedacht.



Die Mitte (15) wirkt zu naheliegend.



Gerade Zahlen und Doppelziffern (11, 22) wirken zu ordentlich.



Übrig bleiben ungerade Zahlen aus dem oberen Mittelfeld wie 7, 13, 17, 19 und 23. Die 17 ist

ungerade, eine Primzahl und liegt weder am Rand noch in der Mitte. Gerade deshalb fühlt

sie sich zufällig an und wird dadurch vorhersagbar. Bei echtem Zufall käme jede Zahl von 1

bis 30 gleich oft vor.



Warum Modelle die 17 wählen

Ein Sprachmodell würfelt nicht. Es berechnet, welches Token am wahrscheinlichsten auf

die Eingabe folgt, und bei „Nenne eine Zufallszahl zwischen 1 und 30“ ist das die 17. Das

Modell hat aus von Menschen geschriebenen Texten gelernt, in denen die 17 oft als

Beispiel für eine beliebige Zahl steht. Die menschliche Verzerrung steckt also schon in

den Trainingsdaten.



Da viele Modelle aus ähnlichen Daten lernen, landen sie bei derselben Zahl. Dasselbe zeigt

sich bei anderen Bereichen: Bei 1 bis 100 kommt oft die 37, bei 1 bis 10 die 7 und die 42 als

Insider-Witz.





Wo im Modell Zufall steckt

Beim Erzeugen jedes Tokens berechnet das Modell eine Wahrscheinlichkeitsverteilung über alle möglichen Tokens, etwa 17 mit 30 %, 23 mit 12 % und 14 mit 9 %. Danach wird aus dieser Verteilung gezogen. Das Ziehen übernimmt die Software um das Modell herum mit einem Pseudozufallsgenerator, nicht das Modell selbst.





Temperatur 0: Es wird immer das wahrscheinlichste Token genommen, also immer 17.



Höhere Temperatur: Auch andere Zahlen kommen vor, aber die Verteilung bleibt schief. 17, 23 und 7 sind weiterhin überrepräsentiert.

Der Sampler ist also pseudozufällig, aber das, woraus er zieht, ist verzerrt. Das Modell selbst hat keinen inneren Würfel.

Gut oder schlecht: Zufall gibt es nicht

Ein Modell kann Zufall nur nachahmen. Ob das ein Problem ist, hängt vom Einsatz ab.

Einsatz

Bewertung

Ideen, Namen, Beispiele variieren

Unkritisch, ein Modell wirkt dabei sogar kreativ

Stichproben, Testdaten, Simulationen

Schlecht, die Verzerrung verfälscht Ergebnisse

Auslosungen, Gewinnspiele, Reihenfolgen

Schlecht, das Ergebnis ist vorhersagbar und kaum fair

Sicherheit, Passwörter, Schlüssel

Gefährlich, vorhersagbare Zahlen sind angreifbar

Auch längere „zufällige“ Zahlenfolgen zeigen menschliche Muster: zu wenige Wiederholungen, zu gleichmäßige Abstände, zu viele Wechsel. Wer Zufall braucht, sollte dem Modell also nicht vertrauen, nur weil die Antwort zufällig aussieht.

Zufall, Genauigkeit und Vereinheitlichung

Die 17 ist kein Fehler, sondern die Grundfunktion eines Sprachmodells: Es wählt, was am besten als Nächstes passt. Bei Fakten ist das gewollt, denn auf „Hauptstadt von Frankreich“ soll eine stark bevorzugte Antwort folgen. Bei Zufall ist dieselbe Eigenschaft ein Nachteil, weil das Modell nicht unterscheiden kann, ob eine bevorzugte Antwort gewollt ist.

Mehr Zufall im Modell ist keine Lösung. Eine höhere Temperatur flacht die Verteilung bei Zahlen ab, lässt aber auch bei Fakten die Fehlerquote steigen. Ein „zufälligeres“ Modell ist deshalb nicht klüger, nur anders eingestellt. Im Experiment lässt sich das erkennen: Je flacher die Häufigkeitsverteilung über viele Wiederholungen, desto zufälliger antwortet das Modell, meist wegen der Temperatur oder des Trainings.

Dahinter steht ein größeres Risiko. Viele Modelle lernen aus ähnlichen Texten und werden ähnlich nachtrainiert, sodass viele Menschen bei vielen Fragen dieselben Antworten, Formulierungen und Blickwinkel bekommen. Die 17 ist ein harmloses, messbares Beispiel für diese Vereinheitlichung. Dagegen helfen mehrere Modelle, mehrfaches Nachfragen und gezieltes Fragen nach Gegenpositionen.

Was hilft





Das Modell Code ausführen lassen, etwa random.randint(1, 30). Der Zufall kommt dann vom Computer.



Ein Tool mit Zufallsquelle anbinden.



Echten Zufall von außen einspeisen, zum Beispiel Würfelwürfe oder einen Zeitstempel, und das Modell nur damit rechnen lassen.

Das Experiment lässt sich leicht nachbauen: Denselben Prompt 100-mal stellen und die Häufigkeiten zählen. Statt einer Gleichverteilung zeigt sich eine Spitze bei 17 mit ein paar Nebenspitzen.