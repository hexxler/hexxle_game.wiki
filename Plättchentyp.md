# Plättchentyp
## Vorgabe
Ein Plättchentyp muss folgende Kriterien erfüllen:
* Eindeutig zuweisbarer Typ

## Implementationsvorschlag
* Enum
* Interface

Für den Anfang werden wir 3 Typen implementieren. Es bietet sich ein Enum an, das später um zusätzliche Werte erweitert werden kann. Das Plättchentyp-Interface ist gewissermassen ein Wrapper für das Enum und bietet uns somit später die Möglichkeit, zusätzliche Funktionen an den Typ zu knüpfen. Konkrete Typen werden mit konkreten Klassen, die das Interface implementieren, umgesetzt.

Wir wählen für die Bezeichnungen der Typen Farbnamen und starten hier mit 
* **Rot**
* **Grün**
* **Blau**