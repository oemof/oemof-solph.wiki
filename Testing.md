Differentiate two types tests: unit tests and integration tests.

**Unit tests**
* laufen sehr schnell durch
* können vom Entwickler häufig angestoßen werden

**Integration tests**
* Wenden exemplarisch Funktionalitäten von _oemof_ an (z.b. _oemof.solph_)
* Test den Zusammenhang der Komponenteninteraktion
 * Testet die generelle Lauffähigkeit eine Beispielapplilkation
 * Durch den automatischen Vergleich mit zuvor erzeugten Ergebnissen der Beispielanwendung wird sichergestellt, dass die inhaltliche Korrektheit gegeben ist

Why do we need integration tests?
* Stellt sicher, dass alle Bereiche , die nicht durch unit tests abgedeckt sind, getestet werden
* Wenn sich Klassen ändern (Attribute oder Methoden), stellen _example tests_ sicher, dass die Funktionalität dennoch gewahrt wird

### Offene Fragen

1. Abgrenzung von Integrationstest zu Systemtest?



