# Plättchenart
## Vorgabe
Eine Plättchenart erfüllt folgende Kriterien:
* Bietet eine Möglichkeit, basierend auf der Position des zu platzierenden Plättchens, herauszufinden, welche anderen Plättchen auf dem Spielfeld für die Punkteberechnung berücksichtigt werden.

Wir starten mit folgender Art:
* Kreisförmig -> alle Plättchen, die auf dem Spielfeld direkt an das zu platzierende Plättchen angrenzen werden, werden für die Punkteberechnung berücksichtigt.

## Implementationsvorschlag
* Interface

Für den Anfang werden wir 1 Art implementieren. Konkrete Arten werden mit konkreten Klassen, die das Interface implementieren, umgesetzt.