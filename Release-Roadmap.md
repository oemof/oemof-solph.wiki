**Roadmap für Version 0.1.0**
* Welche Libs sind betroffen und was soll gemacht werden? (Libs in Klammern sind nicht so relevant für den release)
 * feedinlib - PowerPlants class soll raus, Output API
 * demandlib - Grundstruktur festlegen, I/O API festzurren
 * oemof.solph - Anpassung an neue Core Klassen
 * (oemof.outputlib) - wäre gut, API muss definiert werden, API betrifft dann auch solph
 * (oemof.tools) - aufräumen wäre gut
 * (oemof.db) - ist momentan eher eine sandbox und sollte als solche gekennzeichnet werden
* Was bedeutet 0.1.0?
 * Wir richten uns grob nach dem Semantic Versioning. D.h. wenn wir 0.1.0 releasen, ist das eine Version, mit der wir wirklich zufrieden sin.
* Zeitplan
 * Es sollte vorher noch 0.0.9 (0.0.10...) geben, die schon neue Dinge enthalten wird, die problemlos neben den alten existieren können. Es wird aber keine monatlichen releases mehr geben, sondern nur nach Bedarf, bspw. wenn das Core refactoring fertig ist. Es gibt damit keine release milestones mehr, sondern feature milestones.
* Umgang mit Verstößen gegen den Zeitplan
 * Wenn Zeitplan nicht eingehalten werden kann, muss ein neuer Terminvorschlag gemacht werden und evtl. ein neuer Verantwortlicher gefunden werden.
 * Keine Tickets ohne Deadline.
 * Kommunikation ist essenziell!! Besonders wenn deadlines nicht eingehalten werden können.
* Milestones
 * Bestehende:
   * Milestone 0.1.0
    * 4th oemof developer meeting
    * core -> solph: renamed to 0.0.9 (Ende des Monats fertig und zwischendurch commits hochschieben)
 * Neue
   * 0.1.1 - für Issues die nicht in 0.1.0 Platz finden