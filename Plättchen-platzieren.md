# Plättchen platzieren
## Vorgabe
Im Folgenden wird detailliert, was die Voraussetzungen zum Platzieren eines [Plättchens](https://github.com/hexxler/hexxle_game/wiki/Pl%C3%A4ttchen) sind und die anschliessenden Auswirkungen:
1. (Wenn noch kein Plättchen liegt, ist das erste Plättchen frei setzbar)
2. Ein Plättchen kann nur dort platziert werden, wo es an ein bereits platziertes Plättchen angrenzt.
3. Ist der Ort gefunden, an dem man das Plättchen platzieren möchte, wird das Plättchen dort abgelegt.
4. Das Plättchen macht anhand seiner eigenen [Plättchenart](https://github.com/hexxler/hexxle_game/wiki/Pl%C3%A4ttchenart) aus, welche anderen Plättchen auf dem Spielfeld als relevant eingestuft werden.
5. Das Plättchen rechnet die gewonnen Punkte anhand des eigenen [Plättchentyps](https://github.com/hexxler/hexxle_game/wiki/Pl%C3%A4ttchentyp) und der Typen der relevanten Plättchen aus.
6. Die Punkte werden dem Punktestand gut geschrieben.
7. Das Plättchen wendet sein eigenes [Plättchenverhalten](https://github.com/hexxler/hexxle_game/wiki/Pl%C3%A4ttchenverhalten) an und führt dementsprechende Effekte auf andere Plättchen auf dem Spielfeld aus, die als relevant eingestuft wurden.
8. Das nächste Plättchen kann platziert werden, sofern dem Spieler noch Plättchen zur Verfügung stehen. -> 2.