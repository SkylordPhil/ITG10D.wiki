### Normales Verhalten
Monster spawnen innerhalb eines Kreise, in Gruppen, um den Spieler. <br>
Die Anzahl der Monster ist abhängig von der Zeit, die seit dem Anfang der Sitzung verstrichen ist. <br>
Wenn alle Gruppen gespawnt wurde, erhöht sich die Gamestage, diese erhöht die Schwierigkeit.
<p>
Algorithmus: <br>
Gruppen: 3 + ((Gamestage -1) * 3) <br>
Monster in den Gruppen: Min: 1 + (Gamestage/2), Max: 4 + Zufallszahl(0, Gamestage) <br>

### Boss-Spawn - Nicht implementiert
Boss-Monster spawnen alle 10 Minuten. <br>
Ist der Boss gespawnt wird die Rate halbiert und steigt innerhalb einer Minute auf den Ursprungswert. <br>
<p>
Algorithmus: undefiniert