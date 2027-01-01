# Spielregeln: Nord gegen Süd

- Spielregeln-Version: **1.0.42**
- Spiel-Version: **0.1.38**

## Ziel

Zwei Parteien, **Nord** und **Süd**, treten gegeneinander an. Abwechselnd wird angegriffen und verteidigt. Ein spielbares Programm folgt später. Diese Datei hält die bisher festgelegten Regeln fest.

## Parteien und Start

- Zwei Parteien: Nord und Süd.
- Wer in der ersten Runde angreift, wird zufällig entschieden.
- Beide Parteien erhalten eine Meldung, welche Partei zuerst als angreifende Partei gewählt wurde.
- Danach wechseln Angriff und Verteidigung.
- Nach dem Rundenwechsel erhalten beide Parteien eine Meldung, welche Partei jetzt angreift und welche verteidigt.
- Über jedem Spielfeld steht neben dem Schriftzug der Partei, ob sie Angreifer oder Verteidiger ist.
- Ein Spiel ist: jede Partei greift einmal an.
- Ein Match besteht aus einmal Angreifen und einmal Verteidigen. Das sind zwei Runden und zugleich das Minimum eines Matches.
- Vorerst wird lokal getestet. Später soll das Spiel online über den Browser mit Login laufen.
- In der ersten Testversion gelten keine Kosten für Optionen. Alle bis hierhin definierten Optionen sind frei verfügbar.
- In der ersten Testversion sind von jeder Optionsart höchstens 10 Stück verfügbar.
- In der ersten Testversion gilt die Feldanzahl von Level 1 bis 3: je 5 Felder.
- Am selben Rechner sieht in der ersten Testversion jeder alles. Die Optionen werden nicht verdeckt gesetzt.
- In der ersten Testversion werden alle Setzzeitfristen angezeigt, aber angehalten.
- Die Setzzeitfristen gelten erst ab der ersten lauffähigen Spielversion.
- Die Sonderwirkung von Forschung, Werkstatt, Krankenhaus und Militär kommt später.

## Hauptmenü

- Die Startseite ist das Hauptmenü von Nord gegen Süd.
- Der Hintergrund stellt realistisch wirkendes Holz dar.
- Oben mittig steht der Schriftzug **Nord vs Süd**.
- Das Hauptmenü besteht aus einzelnen Fenstern bzw. Auswahlbereichen.
- Oben rechts liegt der Button **Login**. Er öffnet ein separates Fenster für den zukünftigen Login.
- Links am Rand liegt eine Navigationsleiste. Der Rahmen umfasst den ganzen linken Bereich.
- In der Navigationsleiste liegen die Buttons **Lobby**, **Spielregeln**, **Statistiken**, **Platzhalter 1**, **Platzhalter 2** und **Platzhalter 3**.
- Ganz unten in der Navigationsleiste liegt der Button **Beenden**. Er beendet die Anwendung Nord vs Süd.
- Im Hauptmenü gibt es kein eigenes Fenster **Hauptmenü**. Die Fläche bleibt frei, bis ein Bereich geöffnet wird.
- Jedes geöffnete Fenster im Hauptmenü lässt sich zusätzlich mit einem **X** oben rechts im Fenster schließen.
- **Spielregeln** öffnet eine verkürzte, vorläufige Fassung der Spielregeln.
- **Lobby** führt in die Lobby. Aus der Lobby führt ein Button zurück ins Hauptmenü.
- **Statistiken** öffnet die Statistikanzeige.

### Verkürzte Spielregeln

Nord und Süd greifen abwechselnd an. Ein Match besteht aus einmal Angreifen und einmal Verteidigen, also aus zwei Runden. Die zuerst angreifende Partei wird zufällig gewählt. Beide Parteien erhalten dazu eine Meldung. Nach dem Rundenwechsel erhalten beide Parteien eine Meldung, welche Partei jetzt angreift und welche verteidigt. Über jedem Spielfeld steht neben dem Schriftzug der Partei, ob sie Angreifer oder Verteidiger ist. Der Host stellt vor dem Erstellen die Setzzeit, die Matchart und die eigene Partei ein. Nach dem Erstellen wartet er im Spiel auf einen Gegner und kann dort schon die Farbe wählen. Sobald ein Gegner beigetreten ist, zeigt die Lobby eine Liste mit Spielanzahl, Gegnern, Stand, eingestellten Spielen, noch zu spielenden Spielen und laufenden Spielen. In der Lobby stehen die Setzzeiten **Schnell** = 1 Minute, **Standard** = 2 Minuten und **Geraume Zeit** = 3 Minuten 30 Sekunden. Eine eigene Zeit bleibt möglich, jedoch nicht kürzer als 30 Sekunden und nicht länger als 5 Minuten. In der Menüleiste des Spiels wird nur die vom Host eingestellte oder ausgewählte Setzzeit angezeigt. Nur in der ersten Testversion werden dort alle Setzzeiten angezeigt. In der ersten Testversion werden alle Setzzeitfristen angezeigt, aber angehalten. Die Setzzeitfristen gelten erst ab der ersten lauffähigen Spielversion. Das eigene Spielfeld liegt immer links, der Gegner immer rechts. In der Grundeinstellung stehen die eigenen Kacheln links vom Spielfeld, von oben nach unten mittig. Die Ansicht vom Gegner ist rechts ausgerichtet. Beide Spielfelder haben Koordinaten wie ein Schachbrett: Spalten A bis J, Reihen 1 bis 8. Beide Spielfelder sind vorerst immer ganz auf dem Bildschirm zu sehen. Die Kacheln werden per Drag and Drop verschoben und müssen verbunden bleiben. Eine Option wird gewählt, gesetzt und danach neu gewählt. Mit Rechtsklick lässt sich eine gesetzte Option entfernen oder versetzen. Neben jeder Option stehen Angriff, Verteidigung und die verfügbare Anzahl. Auf der Kachel stehen unten links der Angriffswert in Rot und der Verteidigungswert in Grün. Diese Werte sind doppelt so groß. Eine Angriffsoption trägt ein kleines rotes A, eine Verteidigungsoption ein kleines grünes V. Sind beide Attribute vorhanden, stehen beide Kennzeichen auf der Kachel. In der Testversion sind von jeder Optionsart höchstens 10 Stück verfügbar. Beide Parteien müssen zuerst die Setzzeit starten. Erst danach dürfen beide ihre Optionen auf den verfügbaren Kacheln positionieren. Startet keine Partei die Setzzeit innerhalb von 3 Minuten, erscheint ein Fenster: die Setzzeit wurde innerhalb der Frist von beiden Parteien nicht gestartet, das Match ist beendet, es gibt keine Punkte, beide kehren in die Lobby zurück. Startet nur eine Partei die Setzzeit, hat der Gegner 1 Minute, um ebenfalls zu starten. Tut er das nicht, erscheint das Fenster **Gegner hat Setzzeit nicht gestartet, du bekommst drei Punkte.** Die Partei, die gestartet hat, bekommt 3 Punkte. Die andere Partei erhält den Hinweis, dass sie die Setzzeit innerhalb der Frist nicht gestartet hat und das Spiel verloren hat. Beide setzen ihre Optionen und können früher bestätigen. Die Setzzeit kann in derselben Runde nur einmal gestartet werden. Nach der Setzzeit hat der Angreifer 1 Minute, um den Angriff zu setzen. Er wählt zuerst die eigene Angriffsoption und danach das Gegnerfeld. Die Zuordnung zeigt, mit welcher Option welches Gegnerfeld angegriffen wird. Der Angreifer darf mit seinen gesetzten Angriffsoptionen auch nur eine Kachel des Gegners angreifen, um die Option des Gegners eher vernichten zu können. Mehrere Optionen auf eine Kachel zu setzen bleibt unmöglich. Eine Angriffsoption färbt die Gegnerkachel einfarbig, zwei zweifarbig, drei dreifarbig. Bei mehr als drei Angriffsoptionen auf derselben Gegnerkachel steht die Anzahl auf der Kachel. Während der ganzen Angriffsetzphase leuchtet der Button **Angriff** grün, weil der Angriff jederzeit ausgeführt werden darf. Bei einer Restzeit von 10 Sekunden erscheint im Fenster **Angriff setzen** der Countdown mit dem Hinweis **du hast noch 10 sek.** Der Button **Angriff** steht immer links unter dem eigenen Spielfeld. Er ist halb so groß und hat die Form eines Oktagons. Die Umrandung sieht wie ein Holzhandlauf aus. Solange der Angriff nicht gestartet werden kann bzw. darf, hat der Button die Farbe Rosso Corsa. Nach dem Start des Angriffs werden alle Kacheln sichtbar. Nach weiteren 5 Sekunden zeigen die Kacheln, ob der Gegner dort angegriffen hat. Danach öffnet sich ein Ergebnisfenster mit Schaden, getroffenen Optionen und Punkten. Der Verteidiger erhält 2 Punkte nur dann, wenn eine Option verteidigt hat und in der Runde nicht zerstört wird. Das Ergebnis bleibt höchstens 2 Minuten sichtbar und kann quittiert werden. Haben beide quittiert, folgt ein Fenster zur nächsten Runde oder zum Beenden der Begegnung. Dieser Schritt hat ebenfalls höchstens 2 Minuten. Wenn das Match zu Ende ist, öffnet sich ein Fenster mit dem Hinweis, dass das Match beendet ist, dem Endergebnis und dem Weg zurück zur Lobby. Die Werte der Optionen werden angepasst und bleiben sichtbar, bis die nächste Runde startet. Die erzielten Punkte stehen über den beiden Spielfeldern nahe der Mittellinie in je einem Fenster mit Oktagonform. Danach wechseln die Seiten.

## Match und Lobby

- Aus dem Hauptmenü kommt man in die Lobby. Von der Lobby kommt man zurück ins Hauptmenü.
- Es gibt eine Lobby. Spieler bieten sich dort für Matches an oder erstellen ein Match und warten auf einen Gegner.
- Wenn der Host bzw. der Ersteller nach allen nötigen Einstellungen auf **Match erstellen** drückt, wird er ins Spiel geführt und wartet dort, bis jemand beitritt.
- Im Spiel kann der Host schon Einstellungen vornehmen, zum Beispiel die Farbauswahl.
- Sobald ein Gegner beigetreten ist, zeigt die Lobby eine Liste der Spiele.
- Die Liste zeigt, wie viele Spiele eingestellt sind, wer gegen wen spielt, wie es gerade steht, wie viele Spiele noch gespielt werden und welche Spiele gerade laufen.
- Der Host bzw. der Ersteller muss beim Erstellen vorher die Zeit einstellen, die jede Partei zum Setzen der Optionen bekommt. So kann ein potenzieller Spieler entscheiden, ob er beitritt oder ein anderes Spiel sucht bzw. selbst eines erstellt.
- In der Lobby werden vordefinierte Setzzeiten angezeigt: **Schnell** = 1 Minute, **Standard** = 2 Minuten, **Geraume Zeit** = 3 Minuten 30 Sekunden.
- Die Option, eine eigene Zeit einzustellen, bleibt bestehen. Die eigene Zeit darf nicht kürzer als 30 Sekunden und nicht länger als 5 Minuten sein.
- In der Menüleiste des Spiels wird nur die vom Host eingestellte oder ausgewählte Setzzeit angezeigt.
- Nur in der ersten Testversion werden in der Menüleiste des Spiels alle Setzzeiten angezeigt.
- In der ersten Testversion werden alle Setzzeitfristen angezeigt, aber angehalten.
- Die Setzzeitfristen gelten erst ab der ersten lauffähigen Spielversion.
- Der Host bzw. der Spielersteller wählt beim Erstellen die Partei, mit der er an den Start gehen möchte: **Nord** oder **Süd**. Der Gegner spielt die andere Partei.
- Der Gegner muss bestätigen, um beizutreten. Das gilt für alle Matcharten.
- Ein Match besteht mindestens aus zwei Runden: einmal Angriff und einmal Abwehr.
- Vorauswahl **Solo Match**: ein Spiel. Jede Partei greift einmal an. Danach ist das Match vorbei. Es können neue Gegner gesucht oder mit demselben Gegner noch einmal gespielt werden.
- Vorauswahl **Drei Match**: drei Spiele. Jede Partei greift dreimal an. Danach ist das Match vorbei. Es können neue Gegner gesucht oder mit demselben Gegner noch einmal gespielt werden.
- Vorauswahl **Fünfer Match**: fünf Spiele. Jede Partei greift fünfmal an. Danach ist das Match vorbei. Es können neue Gegner gesucht oder mit demselben Gegner noch einmal gespielt werden.
- Vorauswahl **Frei einstellbar**: die Anzahl der Spiele kann frei eingestellt werden. Es werden so viele Spiele gespielt, wie voreingestellt. Danach ist das Match vorbei. Es können neue Gegner gesucht oder mit demselben Gegner weitergespielt werden.

## Felder, Raster, Belegung

- Jede Partei hat eigene Felder.
- Level 1 bis 3: je 5 Felder. Danach plus 1 Feld pro Level, höchstens 50 Felder.
- In der ersten Testversion gelten je 5 Felder.
- In jeder Runde darf nur die maximale Anzahl an Optionen gesetzt werden, egal was in der Reserve liegt. Die Höchstzahl ergibt sich aus den verfügbaren Kacheln und der festgelegten Belegung.
- Die Felder liegen als Raster, das mit dem Level wächst.
- Die Startform der Felder wird immer von oben nach unten in einer Spalte dargestellt.
- In der Grundeinstellung stehen die eigenen Kacheln links vom eigenen Spielfeld und sind von oben nach unten mittig ausgerichtet.
- Die Ansicht vom Gegner ist rechts ausgerichtet. Die gegnerischen Kacheln stehen in der Grundeinstellung rechts vom gegnerischen Spielfeld und sind von oben nach unten mittig ausgerichtet.
- Die Felder sind vom Spieler frei konfigurierbar.
- Die verfügbaren Kacheln werden per Drag and Drop auf dem eigenen Spielfeld verschoben.
- Felder müssen zusammenhängend in der Vertikalen und in der Horizontalen sein. Verbindungen nur an den Ecken gelten nicht.
- Felder dürfen nicht einzeln stehen.
- Wird eine Kachel so abgelegt, dass sie nicht mit den anderen verbunden ist, darf sie vorerst auf dem Spielfeld liegen bleiben. Diese Kachel blinkt dunkelrot.
- Sind die eigenen Kacheln nicht verbunden, steht mittig unter dem eigenen Spielfeld der Hinweis **Kacheln sind nicht verbunden**.
- Sind die Kacheln des Gegners nicht verbunden, steht mittig unter dem gegnerischen Spielfeld der Hinweis **Gegner hat Kacheln nicht verbunden**.
- Die Fenster für diese Hinweise sind halb so groß wie zuvor.
- Die Hinweise erscheinen nur, sobald Kacheln nicht verbunden sind, und bleiben sichtbar, bis die jeweiligen Kacheln wieder ordnungsgemäß verbunden sind. Eine Bestätigung mit OK ist nicht nötig.
- Sind die verfügbaren Kacheln nach Ablauf der Setzzeit nicht miteinander verbunden, erscheint erneut ein Hinweis, dass die Kacheln zu verbinden sind. Dafür gibt es zusätzlich 10 Sekunden.
- Sind die Kacheln nach diesen 10 Sekunden immer noch nicht verbunden, ist das Spiel für die Partei verloren, die ihre Kacheln nicht verbunden hat. Danach beginnt die nächste Runde.
- Beide Spielfelder haben ein Koordinatensystem wie ein Schachbrett. Die Spalten heißen von links nach rechts **A** bis **J**. Die Reihen heißen von oben nach unten **1** bis **8**.
- **A1** ist das obere linke Feld der jeweiligen Partei. Auf dem eigenen Spielfeld liegt **A** links. Die Gegneransicht ist gespiegelt, deshalb liegt **A** des Gegners rechts.
- Anhand dieser Koordinaten lässt sich erkennen, auf welcher Position die verfügbaren Kacheln stehen.
- Das Raster wird in viereckigen Kacheln der Größe 2 x 2 cm dargestellt.
- Die Kacheln haben einen hellblauen Hintergrund für Spieler Eins und einen hellroten Hintergrund für Spieler Zwei, jeweils mit dunkelgrauer bis schwarzer Umrandung.
- Die Farben der Spieler sind auswählbar. Wer eine Farbe zuerst anklickt, bekommt diese Farbe zugewiesen.
- Der Spieler sieht immer das eigene Spielfeld links, unabhängig davon, ob er Nord oder Süd gewählt hat.
- Der Gegner wird immer auf der rechten Seite angezeigt.
- Beide Parteien sehen immer die Spielfeldkacheln des Gegners.
- In der ersten Testversion am selben Rechner sind auch die gesetzten Optionen sichtbar.
- Auf einem Feld liegt höchstens eine Option. Mehrere Optionen auf eine Kachel zu setzen bleibt unmöglich.
- Der Angreifer darf mit seinen gesetzten Angriffsoptionen auch nur eine Kachel des Gegners angreifen, um die Option des Gegners eher vernichten zu können.
- Mehrere Angriffsoptionen dürfen dieselbe Gegnerkachel treffen. Der Schaden dieser Angriffe wird zusammengezählt.
- Zum Setzen des Angriffs wählt der Angreifer zuerst die eigene Angriffsoption und danach das Gegnerfeld.
- Jede gesetzte Angriffsoption greift höchstens ein Gegnerfeld an.
- Die Zuordnung zeigt, mit welcher Option auf welcher eigenen Position welches Gegnerfeld angegriffen wird.
- Auf der eigenen Angriffskachel steht das angegriffene Gegnerfeld. Auf der Gegnerkachel stehen die angreifenden Optionen mit ihrer eigenen Position.
- Unter dem gegnerischen Spielfeld steht die Liste der gesetzten Angriffe.
- Markiert eine Angriffsoption eine Gegnerkachel, erscheint eine Farbe. Markieren zwei Angriffsoptionen dieselbe Gegnerkachel, erscheint die Kachel zweifarbig. Markieren drei Angriffsoptionen dieselbe Gegnerkachel, erscheint die Kachel dreifarbig. Werden mehr als drei Angriffsoptionen einer Gegnerkachel zugewiesen, steht statt der Farben die Anzahl der angreifenden Optionen auf der Kachel.
- Höchstens 50 Prozent der Felder dürfen belegt werden, 50 Prozent bleiben frei. Bei ungerader Feldzahl darf das zusätzliche Feld belegt werden.
- Mindestens 30 Prozent aller Felder müssen belegt sein, aufgerundet. Bei 5 Feldern also mindestens 2 Felder.
- Es muss immer mindestens eine Verteidigungsoption auf dem Feld stehen.
- Dieselbe Optionsart darf mehrfach gewählt werden, solange Mindestverteidigung, Mindestbelegung und Höchstzahl eingehalten werden.
- Nach dem Setzen einer Option muss dieselbe Optionsart neu gewählt werden, wenn sie erneut gesetzt werden soll. Das ist möglich, solange von dieser Optionsart noch Stücke verfügbar sind.
- Mit Rechtsklick auf eine gesetzte Option öffnet sich ein kleines Auswahlmenü. Dort lässt sich die Option entfernen oder versetzen.
- Auf Level 1 bis 3 sind nur die drei Startoptionen verfügbar, und es sind auch nur drei Optionen auswählbar.

### Feldanzahl nach Level

- Level 1 bis 3: 5 Felder
- Ab Level 4: plus 1 Feld pro Level
- Höchstzahl: 50 Felder

## Reserve

- Level 1 bis 4: die Reserve hat noch keine Funktion.
- Ab Level 5: Reserve verfügbar, mit 3 Reservisten bestückbar.
- Ab Level 10: Reserve mit 6 Reservisten bestückbar.
- Die Reserve fasst später höchstens 10 Optionen.
- Zugriff auf die Reserve nur in der Vorbereitung. Während Angriff oder Verteidigung ist die Reserve nicht verfügbar.

## Punkte und Erfolg

Alle Spiele ab Level 1 werden gleich bewertet. Es ändern sich nur die freigeschalteten Möglichkeiten und die Spieldauer durch Strategie und Aufbau.

- Ein Spiel ist einmal Angreifen und einmal Verteidigen.
- Erfolg hat, wer am Ende mehr Punkte als der Gegner hat.
- Bei Gleichstand bekommt der Verteidiger einen Punkt mehr und gilt damit als Gewinner.
- Angreifer: 1 Punkt pro Treffer.
- Angreifer: bei Zerstörung zusätzlich 2 Punkte, zusammen also 3 Punkte.
- Angreifer: Angriffe ohne Treffer geben 0 Punkte.
- Verteidiger: 2 Punkte, nur wenn eine Option verteidigt hat und in der Runde nicht zerstört wird.
- Wird die verteidigende Option zerstört, gibt es für diese Verteidigung keine Punkte.
- Bricht eine Seite ab oder bestätigt sie nicht, bekommt das Gegenüber 3 Punkte. Das Spiel endet, das Gegenüber gewinnt.

## Levelaufstieg

- Bis Level 9: 3 erfolgreiche Spiele, dann ein Level höher.
- Ab Level 10: 5 erfolgreiche Spiele.
- Ab Level 25: 10 erfolgreiche Spiele.
- Ab Level 50: 20 erfolgreiche Spiele, danach bleibt diese Schwelle.
- Level 99 ist das normale Höchstlevel.
- Nach 5000 gewonnenen Spielen: Level 100 Star Gamer.
- Ein erfolgreiches Spiel ist ein Punktesieg.

## Optionen nach Level

In der ersten Testversion sind alle hier definierten Optionen frei verfügbar, unabhängig vom Level. Von jeder Optionsart sind in der Testversion höchstens 10 Stück verfügbar. Die Level-Freischaltung gilt für die spätere Vollversion.

### Level 1 bis 3, immer verfügbar

- Bogenschütze1, Angreifer
- Steinzwille1, Angreifer
- Kleines Holzschild1, Verteidiger

### Ab Level 4

- Armbrustschütze1, Angreifer
- Großes Holzschild1, Verteidiger

### Ab Level 6

- Steinschleuder1, Angreifer
- Steinmauer1, Verteidiger

### Ab Level 7

- Gebäude Forschung1

### Ab Level 8

- Werkstatt1
- Krankenhaus1

### Ab Level 10

- Einfaches Schwarzpulver-Gewehr1, Angreifer
- Pistole1, Angreifer
- Kanone1, Angreifer
- Bastion1, Verteidiger
- Erdwall1, Verteidiger
- Rüstung1, Verteidiger

### Ab Level 13

- Forschung2, Verbesserung von Forschung1
- Gebäude Militär1

### Ab Level 14

- Soldat, Angriff +3, Verteidigung +2
- Bastion2, Verteidiger
- Erdwall2, Verteidiger
- Rüstung2, Verteidiger

### Ab Level 15

- Gewehr2, Angreifer
- Pistole2, Angreifer
- Kanone2, Angreifer

## Werte der Optionen

- Angriffsoptionen mit 1: Angriff +1, Verteidigung +2.
- Reine Verteidigungsoptionen mit 1: Angriff +0, Verteidigung +2.
- Eine Verteidigungsoption1 kann ein direkt anliegendes Nachbarfeld im Raster mit +1 Verteidigung unterstützen. Dann hat sie auf dem eigenen Feld +1 Verteidigung weniger. Die Verteidigungspunkte werden also geteilt.
- Anliegend im Raster: oben, unten, links, rechts, sofern dort ein eigenes Feld liegt.
- Angriffs- und Verteidigungsoptionen mit 2 werden doppelt aufgewertet. Angriff2: Angriff +2, Verteidigung +4. Verteidigung2: Angriff +0, Verteidigung +4, Unterstützung eines Nachbarfelds +2 bei eigener Verteidigung +2.
- Soldat: Angriff +3, Verteidigung +2.
- Gebäude belegen ein Feld. Forschung schaltet Verbesserungen frei. Werkstatt repariert oder baut. Krankenhaus beschleunigt Regeneration. Militär stärkt Soldaten.
- In der ersten Testversion haben Forschung, Werkstatt, Krankenhaus und Militär noch keine Sonderwirkung. Sie zählen mit ihrer Verteidigung.
- Gebäude mit Angriffsoption werden hinter dem Wert mit **A** gekennzeichnet, zum Beispiel Geschützturm1A.
- Gebäude zur reinen Verteidigung werden hinter dem Wert mit **V** gekennzeichnet, zum Beispiel Steinmauer1V.
- Gebäude mit Wert 1 und Kennung A: Angriff +3, Verteidigung +2.
- Gebäude mit Wert 1 und Kennung V: Angriff +0, Verteidigung +4.
- Gebäude ohne Kennung A oder V erhalten automatisch immer Verteidigung +5. Dazu gehören Forschung1, Werkstatt1, Krankenhaus1 und Militär1.
- Gebäude werden nur in Einerschritten aufgewertet, also immer nur um den Faktor 1.
- Eine Aufwertung ist nur einmal pro Level möglich, falls sie verfügbar ist.
- Bei einer Aufwertung von Gebäuden mit A oder V steigen Angriff und Verteidigung jeweils nur um 1.
- Gebäude mit A oder V, die nur Angriff oder nur Verteidigung haben, werden nur in diesem Bereich um 1 erhöht.
- Gebäude ohne A und V bekommen bei jeder Aufwertung immer +2 Verteidigung dazu.
- Beispiel: Forschung1 mit Verteidigung +5 wird zu Forschung2 mit Verteidigung +7.

## Rundenablauf

1. Der Host stellt beim Erstellen die Setzzeit, die Matchart und die eigene Partei ein. In der Lobby stehen die Setzzeiten **Schnell** = 1 Minute, **Standard** = 2 Minuten und **Geraume Zeit** = 3 Minuten 30 Sekunden. Eine eigene Zeit bleibt möglich, jedoch nicht kürzer als 30 Sekunden und nicht länger als 5 Minuten. Dieselbe Zeit gilt für beide Seiten. Die Partei ist **Nord** oder **Süd**. Nach **Match erstellen** wird der Host ins Spiel geführt und wartet dort auf einen Gegner. Dort kann er schon die Farbe wählen. In der Menüleiste des Spiels wird nur die vom Host eingestellte oder ausgewählte Setzzeit angezeigt. Nur in der ersten Testversion werden dort alle Setzzeiten angezeigt.
2. In einem Match setzen beide Parteien einmal Optionen für den Angriff und für einen möglichen Gegenschlag.
3. Beide Parteien müssen die Setzzeit starten. Erst wenn beide die Setzzeit gestartet haben, dürfen beide ihre Optionen auf den verfügbaren Kacheln positionieren.
4. Startet keine der beiden Parteien die Setzzeit innerhalb von 3 Minuten, erscheint ein Fenster mit dem Hinweis, dass die Setzzeit innerhalb der Frist von beiden Parteien nicht gestartet worden ist. Das Match ist beendet. Es gibt keine Punkte. Beide Parteien werden zurück in die Lobby verwiesen.
5. Startet nur eine Partei die Setzzeit, hat der Gegner 1 Minute, um ebenfalls seine Setzzeit zu starten. Startet er nicht, erscheint nach 1 Minute das Fenster **Gegner hat Setzzeit nicht gestartet, du bekommst drei Punkte.** Die Partei, die die Setzzeit gestartet hat, bekommt 3 Punkte. Der Gegner, der die Setzzeit nicht gestartet hat, bekommt keine Punkte und den Hinweis, dass er die Setzzeit innerhalb der Frist nicht gestartet hat und das Spiel verloren hat.
6. In der vorgegebenen Zeit verschieben Angreifer und Verteidiger ihre Kacheln per Drag and Drop und setzen ihre Optionen auf die eigenen Felder. Eine Option wird nach dem Setzen neu gewählt. Mit Rechtsklick lässt sich eine gesetzte Option entfernen oder versetzen. Es darf nur die maximale Anzahl gesetzt werden. Unverbundene Kacheln blinken dunkelrot.
7. In der ersten Testversion am selben Rechner sehen beide Seiten das Setzen der Optionen.
8. Beide Parteien haben einen Bestätigungsbutton. Wer früher fertig ist, bestätigt das Setzen und muss nicht bis zum Ablauf der eingestellten Zeit warten. Bestätigen ist nur möglich, wenn die eigenen Kacheln verbunden sind.
9. Die Setzzeit kann in derselben Runde von jeder Partei nur einmal gestartet werden.
10. In der ersten Testversion werden alle Setzzeitfristen angezeigt, aber angehalten. Dazu gehören die Frist zum Starten der Setzzeit, die Frist für den Gegnerstart, die Setzzeit selbst und die Zusatzzeit zum Verbinden der Kacheln. Diese Fristen gelten erst ab der ersten lauffähigen Spielversion.
11. Läuft die Setzzeit ab und sind die Kacheln einer Partei nicht verbunden, erscheint der Hinweis, dass die Kacheln zu verbinden sind. Diese Partei erhält zusätzlich 10 Sekunden. Bleiben die Kacheln danach unverbunden, verliert diese Partei das Spiel, und die nächste Runde beginnt.
12. Nach der Setzzeit hat der Angreifer 1 Minute, um den Angriff zu setzen. Er wählt zuerst die eigene Angriffsoption und danach das Gegnerfeld. Jede gesetzte Angriffsoption greift höchstens ein Gegnerfeld an. Die Zuordnung zeigt, mit welcher Option auf welcher eigenen Position welches Gegnerfeld angegriffen wird. Der Angreifer darf **Angriff** jederzeit in dieser Minute drücken. Mehrere Angriffsoptionen dürfen dieselbe Gegnerkachel treffen, auch nur eine einzige Gegnerkachel. So kann der Angreifer die Option des Gegners eher vernichten. Mehrere Optionen auf eine eigene Kachel zu setzen bleibt unmöglich. Eine zugewiesene Angriffsoption färbt die Gegnerkachel einfarbig, zwei zweifarbig, drei dreifarbig. Bei mehr als drei Angriffsoptionen auf derselben Gegnerkachel steht die Anzahl auf der Kachel. In der ersten Testversion sind je 5 Felder verfügbar.
13. Der Button **Angriff** steht immer links unter dem eigenen Spielfeld. Er ist halb so groß und hat die Form eines Oktagons. Die Umrandung sieht wie ein Holzhandlauf aus. Solange der Angriff nicht gestartet werden kann bzw. darf, hat der Button die Farbe Rosso Corsa. Während der ganzen Angriffsetzphase leuchtet er grün, weil der Angriff jederzeit ausgeführt werden darf und kann.
14. Unter dem Button steht das Fenster **Angriff setzen**. Bei einer Restzeit von 10 Sekunden wird dort der Countdown eingeblendet mit dem Hinweis **du hast noch 10 sek.**
15. Sobald **Angriff** gedrückt wurde, kann der Verteidiger nichts mehr verändern und muss den Angriff abwarten.
16. Drückt der Angreifer **Angriff** nicht innerhalb der 1 Minute, startet der Angriff automatisch.
17. Nach dem Start des Angriffs werden alle Kacheln sichtbar gemacht.
18. Nach weiteren 5 Sekunden wird auf den Kacheln angezeigt, ob der Gegner dort angegriffen hat. Alle markierten Felder werden mit einem Schwertsymbol gekennzeichnet. Leeres Feld: kein Schaden. Belegtes Feld: Treffer auf die dortige Option.
19. Wurde ein Feld mit Option getroffen, markiert ein kleiner grüner Haken das Feld und zeigt Schaden oder Zerstörung bis zum Start der nächsten Runde.
20. Wurde nichts getroffen, wird das Feld bis zum Start der nächsten Runde mit einem kleinen roten X gekennzeichnet.
21. Die Werte der getroffenen Optionen werden angepasst und bleiben für alles sichtbar, bis die nächste Runde gestartet wird.
22. Die erzielten Punkte stehen über den beiden Spielfeldern nahe der Mittellinie. Jede Seite hat dafür ein eigenes Fenster mit Oktagonform.
23. Nach dem Angriff öffnet sich ein Fenster. Darin steht, wer wie viel Schaden angerichtet hat, welche Optionen getroffen wurden und welche Punkte wer wofür bekommt.
24. Das Ergebnis bleibt höchstens 2 Minuten sichtbar und kann mit einem Button quittiert werden.
25. Haben beide Parteien das Ergebnis quittiert, öffnet sich ein Fenster mit einem Button zur nächsten Runde bzw. zum Beenden der Begegnung.
26. Dieser Button muss ebenfalls innerhalb von höchstens 2 Minuten gedrückt werden. Wird er nicht gedrückt, beginnt automatisch die nächste Runde oder die Begegnung wird beendet.
27. Nach dem Angriff einer Partei wechseln die Seiten. Der bisherige Angreifer verteidigt, der bisherige Verteidiger greift an. Beide Parteien erhalten eine Meldung, welche Partei jetzt angreift und welche verteidigt.
28. Ein Match ist nach zwei Runden vorbei: einmal angreifen und einmal verteidigen. Beim Solo Match ist das ein Angriff und eine Verteidigung.
29. Wenn das Match zu Ende ist, öffnet sich ein Fenster. Darin steht, dass das Match beendet ist, das Endergebnis und ein Hinweis zurück zur Lobby.

## Layout

- Das Spielfeld wird durch eine klar sichtbare Linie in der Mitte getrennt.
- Links liegt immer das eigene Spielfeld, rechts immer das Spielfeld des Gegners.
- Über jedem Spielfeld steht neben dem Schriftzug **Nord** und neben dem Schriftzug **Süd**, ob die Partei Angreifer oder Verteidiger ist.
- In der Grundeinstellung stehen die eigenen Kacheln links vom eigenen Spielfeld, von oben nach unten mittig.
- Die Ansicht vom Gegner ist rechts ausgerichtet. Die gegnerischen Kacheln stehen in der Grundeinstellung rechts vom gegnerischen Spielfeld, von oben nach unten mittig.
- Links oder rechts entsteht eine Menüleiste mit Platz für die verfügbaren Optionen. Die Leiste schließt mit dem Bildschirmrand ab, damit das Layout den ganzen Bildschirm nutzt.
- Beide Spielfelder sind vorerst immer ganz auf dem Bildschirm zu sehen.
- Wegen der Koordinatenbuchstaben und -zahlen ist die Menüleiste im Spiel etwas schmaler, damit beide Spielfelder wieder ganz auf den Bildschirm passen.
- Oben in der Menüleiste des Spiels liegen die Buttons **Lobby** und **Abbruch**. **Lobby** führt zurück in die Lobby. **Abbruch** führt zurück ins Hauptmenü.
- Neben jeder wählbaren Option stehen der Angriffswert, daneben der Verteidigungswert und die Anzahl der noch verfügbaren Stücke dieser Optionsart. Der Angriffswert steht immer zuerst.
- In der Menüleiste des Spiels wird nur die vom Host eingestellte oder ausgewählte Setzzeit angezeigt.
- Nur in der ersten Testversion werden in der Menüleiste des Spiels alle Setzzeiten angezeigt.
- Eine Angriffsoption ist auf der Kachel mit einem kleinen roten **A** gekennzeichnet.
- Eine Verteidigungsoption ist auf der Kachel mit einem kleinen grünen **V** gekennzeichnet.
- Sind Angriff und Verteidigung beide vorhanden, trägt die Kachel das kleine rote **A** und das kleine grüne **V**.
- Unten links auf der Kachel stehen die Werte der Option: der Angriffswert in Rot, daneben der Verteidigungswert in Grün.
- Die Anzeigen der Werte in den Kacheln sind doppelt so groß.
- Der Button **Angriff** steht immer links unterhalb des eigenen Spielfeldes.
- Der Button **Angriff** ist halb so groß und hat die Form eines Oktagons.
- Die Umrandung des Buttons **Angriff** sieht wie ein Holzhandlauf aus.
- Solange der Angriff nicht gestartet werden kann bzw. darf, hat der Button **Angriff** die Farbe Rosso Corsa.
- Während der ganzen Angriffsetzphase leuchtet der Button **Angriff** grün.
- Unter dem Button **Angriff** steht ein eigenes Fenster mit der Beschriftung **Angriff setzen**.
- Unter dem gegnerischen Spielfeld steht die Liste der gesetzten Angriffe mit Option, eigener Position und Gegnerfeld.
- Bei einer Restzeit von 10 Sekunden erscheint in diesem Fenster der Countdown mit dem Hinweis **du hast noch 10 sek.**
- Nach dem Angriff öffnet sich ein Ergebnisfenster. Nach dem Quittieren beider Parteien öffnet sich ein Fenster zur nächsten Runde bzw. zum Beenden der Begegnung.
- Nach dem Start des Angriffs werden alle Kacheln sichtbar gemacht.
- Nach weiteren 5 Sekunden zeigen die Kacheln, ob der Gegner dort angegriffen hat.
- Die angepassten Werte der Optionen bleiben sichtbar, bis die nächste Runde gestartet wird.
- Über den beiden Spielfeldern nahe der Mittellinie steht je ein Fenster mit Oktagonform für die erzielten Punkte.
- Beide Spielfelder haben Koordinaten wie ein Schachbrett: Spalten **A** bis **J**, Reihen **1** bis **8**.
- Das Raster des Spielfelds ist weiß mit kleinen dünnen schwarzen Linien und in Vierecke von 2 x 2 cm unterteilt. Die verfügbaren Spielfeldkacheln werden daran ausgerichtet.
- Die Spielfeldkacheln selbst bleiben 2 x 2 cm groß, mit der gewählten Spielerfarbe und dunkelgrauer bis schwarzer Umrandung.
- Unter dem eigenen Spielfeld erscheint mittig der Hinweis **Kacheln sind nicht verbunden**, solange die eigenen Kacheln nicht verbunden sind.
- Unter dem gegnerischen Spielfeld erscheint mittig der Hinweis **Gegner hat Kacheln nicht verbunden**, solange die gegnerischen Kacheln nicht verbunden sind.
- Die Fenster für diese Hinweise sind halb so groß.
- Im Spielermenü gibt es eine Anzeige und Tauschoption für Punkte und Kredits sowie eine Statistikanzeige.

## Kredits und Statistik

- Punkte können in Kredits getauscht werden. 1 Punkt entspricht 100 Kredits.
- Im Spielermenü gibt es eine Anzeige der Punkte und Kredits sowie eine Tauschoption.
- Im Spielermenü gibt es eine Statistikanzeige.
- Die Statistik zeigt die insgesamt gesammelten bzw. verdienten Punkte, Abschüsse, Zerstörungen auf der Gegnerseite, Verluste auf der eigenen Seite sowie gewonnene und verlorene Spiele.
- Mit Kredits sollen später Optionen gekauft, verbessert, erneuert und repariert werden.
- In der ersten Testversion gelten keine Kosten für Optionen.
- In der ersten Testversion sind von jeder Optionsart höchstens 10 Stück verfügbar.

## Haltbarkeit, Schaden, Regeneration

- Die Verteidigung einer Option ist zugleich ihre Haltbarkeit. Eine Standard- bzw. Verteidigungsoption1 startet mit Haltbarkeit 2.
- Angriff +1 verursacht Schaden 1. Beispiel: Verteidigung +2 minus Schaden 1 ergibt Haltbarkeit 1. Ein weiterer Treffer mit Schaden 1 ergibt 0, die Option ist zerstört.
- Beschädigte Angriffsoptionen greifen immer nur mit der Hälfte ihres Angriffswerts an. Angriff +1 wird dann zu Schaden 0,5. Angriff +2 wird dann zu Schaden 1.
- Wird eine unbeschädigte Option mit Haltbarkeit 2 von Schaden 0,5 getroffen, sinkt die Haltbarkeit auf 1,5. Sie gilt als beschädigt und greift danach selbst nur noch mit halbem Angriff an.
- Eine Option ist zerstört bei Haltbarkeit 0.
- Beispiele: 2 minus 1 ergibt 1. 2 minus 0,5 ergibt 1,5. 1,5 minus 0,5 ergibt 1. 1 minus 1 ergibt 0. 0,5 minus 0,5 ergibt 0.
- Beschädigt ist jede Option unter ihrer vollen Haltbarkeit. Sie darf weiter angreifen und verteidigen, ist aber schwächer.
- Der Spieler darf eine beschädigte Option weiter nutzen oder sie eine Runde aussetzen lassen.
- Regeneration heilt 0,5 Haltbarkeit pro Aussetz-Runde, kostenlos über Rundenzeit. Aus 1,5 wird 2. Aus 1 wird 1,5.
- Zerstörte Optionen bleiben zerstört.
- Später: stärkere Optionen, mehr Haltbarkeit, längere Regeneration im Verhältnis, sowie Sofort-Reparatur gegen Kredits.

## Spielende

- Das Match endet nach zwei Runden: einmal Angriff und einmal Abwehr.
- Wenn das Match zu Ende ist, öffnet sich ein Fenster mit dem Hinweis, dass das Match beendet ist, dem Endergebnis und dem Weg zurück zur Lobby.
- Der Verteidiger hat keine Optionen mehr.
- Eine Seite gibt auf, bricht ab, beendet das Spiel oder loggt sich aus. Das Gegenüber bekommt 3 Punkte und gewinnt.
- Startet keine Partei die Setzzeit innerhalb von 3 Minuten, endet das Match ohne Punkte. Beide Parteien kehren in die Lobby zurück.
- Startet nur eine Partei die Setzzeit und der Gegner startet innerhalb von 1 Minute nicht, bekommt die startende Partei 3 Punkte. Der Gegner hat das Spiel verloren.
- Wird das Ergebnisfenster oder das Fenster zur nächsten Runde nach 2 Minuten nicht bedient, läuft der Ablauf automatisch weiter.
- Sind die Kacheln einer Partei nach der Setzzeit und der zusätzlichen Verbindungszeit von 10 Sekunden nicht verbunden, verliert diese Partei das Spiel. Danach beginnt die nächste Runde.

## Noch offen

- Genaue Nutzenwerte der Gebäude, etwa wie stark Krankenhaus die Regeneration beschleunigt. Die Sonderwirkung kommt nach der ersten Testversion.
- Ab welchem Level Geschützturm1A und Steinmauer1V freigeschaltet werden.
- Welche Farben außer Hellblau und Hellrot zur Auswahl stehen.
- Genaue Kreditpreise für Kauf, Verbesserung, Erneuerung und Reparatur.

## Desktop-Symbol

Zum späteren Spielstart liegt auf dem Windows-Desktop das Symbol **Nord gegen Süd** mit **N & S**. Ein Klick öffnet vorerst den Projektordner. Das Spiel selbst ist noch nicht startbar.

## Versionen

- Die Spielregeln haben eine eigene Versionsnummer, aktuell **1.0.42**.
- Das Spiel hat eine eigene Versionsnummer, aktuell **0.1.38**.
- Bei jeder Änderung an den Spielregeln steigt die Regelversion.
- Bei jeder Änderung am Spiel steigt die Spielversion.
- Die aktuelle Regel-Fassung liegt als PDF auf dem Desktop.
