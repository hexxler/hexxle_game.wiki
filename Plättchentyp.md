# Plättchentyp
## Vorgabe
Ein Plättchentyp muss folgende Kriterien erfüllen:
* Eindeutig zuweisbarer Typ
* Eindeutiges Punkteverhältnis zu sämtlichen anderen Plättchentypen

Wir wählen für die Bezeichnungen der Typen Farbnamen und starten hier mit 
* **Rot**
* **Grün**
* **Blau**

Für die Beziehungen starten wir mit folgenden Punkteverhältnissen:
* Rot
  - Rot: + 0
  - Blau: - 1
  - Grün: + 1
  - Violett: + 2
  - Gelb: -2
* Blau
  - Rot: + 1
  - Blau: + 1
  - Grün: - 2
  - Violett: 0
  - Gelb: 3
* Grün
  - Rot: - 1
  - Blau: - 1
  - Grün: + 2
  - Violett: 4
  - Gelb: -5
* Violett
  - Rot: - 1
  - Blau: - 1
  - Grün: 5
  - Violett: 2
  - Gelb: -3
* Gelb
  - Rot: 3
  - Blau: 3
  - Grün: -3
  - Violett: -3
  - Gelb: -3

| Typ des zu platzierenden Plättchen | Rot | Blau | Grün |
|------------------------------------|----:|-----:|-----:|
| Rot                                |   0 |   -1 |   +1 |
| Blau                               |  +1 |   +1 |   -2 |
| Grün                               |  -1 |   -1 |   +2 |

## Implementationsvorschlag
* Enum
* Interface

Für den Anfang werden wir 3 Typen implementieren. Es bietet sich ein Enum an, das später um zusätzliche Werte erweitert werden kann. Das Plättchentyp-Interface ist gewissermassen ein Wrapper für das Enum und bietet uns somit später die Möglichkeit, zusätzliche Funktionen an den Typ zu knüpfen. Konkrete Typen werden mit konkreten Klassen, die das Interface implementieren, umgesetzt.