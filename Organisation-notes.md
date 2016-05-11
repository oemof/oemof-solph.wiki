## Developer rules

### Merging rules

**_Team-Beschreibung irgendwo rein?_**

##### Pull request --> in Developer Rules und readme 
* kurze Anleitung: wie mache ich eine PR? **_--> bitte ergänzen!_**
* How to contribute: PR **_erledigt_**
* in dem Zuge auch clone-Adresse berichtigen (in readme)

##### Pull requests: Änderungen/new features/bug fixes / How to review
**_erledigt_**
* Merge-Recht nur für Team-Mitglieder
* Wenn PR erstellt wird beginnt ein Zeitlimit
  * tiefgreifende Änderungen (!), Schnittstellen --> 15 Arbeitstage, dann Konsens (inkl. stiller Konsens) = Merge-Recht
  * wenn nur ein feature hinzugefügt wird --> 10 Arbeitstage, dann Konsens (inkl. stiller Konsens) = Merge-Recht
  * großer/umfangreicher bug fix --> 4-Augen-Prinzip (mit PR)
  * kleiner bug fix --> kann allein entschieden werden (ohne PR)
  * typos --> direkt in dev-branch (fast forward)

##### Tests **_--> bitte ergänzen!_** ganz unten in den developer notes ist schon was zu Tests
* Ordner tests --> muss durchlaufen?
* AppVeyor/Travis CI


### How-to-release
* wird zur rule
* Uwe schaut nochmal drüber

## Decision making

##### write/push access --> which can be translated to: "Who belongs to which team and who decides who belongs?"
* je library ein Team + oemof (Orga) + oemof-namespace
* heute Zuteilung zu Teams
* Konsensentscheidung bei neuen Mitgliedern

##### Real life meetings, web conferences
* Vorschlag:
  * halbjährliches Real life meeting + halbjährliche Webkonferenz (zeitlich versetzt)
  * Teams können eigene Webkonferenzen machen und sprechen sich hierzu separat ab
  * Themenbezogene Webkonferenzen nach Absprache
  * Evtl. Themenschwerpunkte beim Realtreffen mit partieller Teilnahme

## Documentation

## Additional stuff

##### release cycle
##### Pro/Kontra-Diskussion eigene repos für namespace libraries
Eigenes Repository
* Kontra: Dokumentation könnte zerfasern (z.B. keine automatischen Links zur Elternklasse)
* Pro: Rechte sind einfacher zuzuordnen
* Pro: Issues können einfacher sortiert werden (Abhilfe: Tags und/oder Keyword im Titel: "solph: Optimisation does not work")