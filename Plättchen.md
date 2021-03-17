# Plättchen
## Vorgabe
Ein Plättchen erfüllt folgende Kriterien:
* Es hat einen Status (im [Stapel](https://github.com/hexxler/hexxle_game/wiki/Pl%C3%A4ttchenstapel), in der Auslage, auf dem [Spielfeld](https://github.com/hexxler/hexxle_game/wiki/Spielfeld)).
* Es hat einen Platz im Stapel, in der Auslage oder im Spielfeld.
* Es hat ein Plättchenobjekt, das das Plättchen visuell repräsentiert.
* Es hat einen [Plättchentyp](https://github.com/hexxler/hexxle_game/wiki/Pl%C3%A4ttchentyp).
* Es hat eine [Plättchenart](https://github.com/hexxler/hexxle_game/wiki/Pl%C3%A4ttchenart).
* Es hat ein [Plättchenverhalten](https://github.com/hexxler/hexxle_game/wiki/Pl%C3%A4ttchenverhalten).
* Bietet einen Prozess, der ausgelöst wird, wenn das [Plättchen platziert](https://github.com/hexxler/hexxle_game/wiki/Pl%C3%A4ttchen-platzieren) wird.
  - Punkteberechnung, die den eigenen Platz, den eigenen Plättchentyp, die eigene Plättchenart und die Typen der Plättchen, die durch die eigene Plättchenart ausgemacht werden, verbindet und daraus die erhaltenen Punkte berechnet.
  - Verhaltensanwendung, die den eigenen Platz, das eigene Plättchenverhalten und die Plättchen, die durch die eigene Plättchenart ausgemacht werden verbindet und entsprechend dem eigenen Verhalten weitere Aktionen ausführt.

## Implementationsvorschlag
Composition