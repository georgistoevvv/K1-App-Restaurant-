SPEC.md – Bella Vista
Projekt: Smart Applications, HTW Berlin, Wintersemester 2026/27 Kunde: K1, Marco Ferretti, Inhaber Restaurant Bella Vista Standorte: Berlin-Kreuzberg (seit 2008) und Berlin-Spandau (seit 2018) Dokumentstand: Nach Meeting 1 (12 Nachrichten) und Meeting 2 (8 Nachrichten) Quellenkürzel: M1-01 bis M1-12 und M2-01 bis M2-08 bezeichnen die Antworten des KI-Kunden. M2-08 beantwortet die letzte Fachfrage nicht, sondern enthält nur eine erneute Unternehmensvorstellung.
1. Ausgangslage und Ziel
Bella Vista verwaltet Reservierungen und Bestellungen überwiegend in getrennten Papierheften und auf Bestellzetteln. Zusätzlich existiert eine Google-basierte Online-Reservierungsmöglichkeit, deren Anfragen nicht immer in die Hefte übertragen werden. Dadurch kam es bereits zu Doppelbelegungen. Die beiden Standorte haben unterschiedliche Speisekarten, und Informationen zu Stammgästen, Bella-Card-Rabatten und Restaurantbesuchen werden bislang nicht zuverlässig zentral erfasst. Der Inhaber benötigt eine gemeinsame, standortbezogene Anwendung, in der Mitarbeitende Reservierungen, Tischbelegungen und Bestellungen bearbeiten können. (M1-01, M1-02, M1-04, M1-05, M1-06, M2-02, M2-03)
Ziel der ersten Version (MVP):
	1.	Reservierungen aus Telefon, Walk-in und Online in einer einheitlichen Übersicht verwalten, Tische zuweisen und Status einschließlich No-Shows verfolgen.
	2.	Bestellungen und Bestellpositionen digital erfassen, an die Küche weitergeben, standortspezifische Speiseangebote beachten und Rechnungen einschließlich getrennter Zahlung erstellen.
	3.	Gäste standortübergreifend anhand ihrer Telefonnummer erkennen, bezahlte Besuche erfassen und Bella-Card-Rabatte korrekt anwenden.
Diese Reihenfolge wurde vom Kunden ausdrücklich als seine Top-3-Priorisierung genannt. (M1-12; Detail getrennte Zahlung aus M2-07)
2. Entitäten (8)
Die folgenden Entitätstypen bilden ein fachliches Kernmodell. Interne IDs sind Modellierungsvorschläge; nicht jedes technische Detail wurde vom Kunden vorgegeben. Zusätzliche Daten, etwa zu Rechnungen, Catering oder Schichteinsätzen, werden unter „Offene Modellierungsfragen“ behandelt.
|Entität            |Schlüssel           |Fachliche Attribute (Auswahl)                                                                        |Beleg                     | |-------------------|--------------------|-----------------------------------------------------------------------------------------------------|--------------------------| |**Kunde**          |`kunde_id` (intern) |`name`, `telefonnummer` (eindeutiges Suchmerkmal), `besuchsanzahl`, `bella_card_aktiv`, `firmenkunde`|M1-04, M2-01, M2-04       | |**Standort**       |`standort_id`       |`name`, `adresse`, `eroeffnungsjahr`                                                                 |M1-01, M1-06, M2-08       | |**Tisch**          |`tisch_id`          |`tisch_nummer`, `kapazitaet`, `standort_id`                                                          |M1-02, M1-12              | |**Reservierung**   |`reservierung_id`   |`datum`, `uhrzeit`, `personenanzahl`, `status`, `quelle`                                             |M1-02, M1-09, M2-02, M2-03| |**Mitarbeiter**    |`mitarbeiter_id`    |`name`, `rolle`, `heimatstandort_id`, `aktiver_einsatzstandort_id`                                   |M1-05, M1-08, M2-06       | |**Gericht**        |`gericht_id`        |`bezeichnung`, `preis`, `kategorie`, `menueart`                                                      |M1-03, M1-05, M1-06       | |**Bestellung**     |`bestellung_id`     |`zeitpunkt`, `status`, `tisch_id`, `aufnehmender_mitarbeiter_id`                                     |M1-05, M1-07, M2-07       | |**Bestellposition**|`bestellposition_id`|`gericht_id`, `menge`, `einzelpreis`, `status`, `stornogrund`                                        |M2-07                     |
Attribut-Hinweise: kategorie, menueart, bestellung.status und die internen Schlüssel sind fachlich sinnvolle Modellierungsannahmen, jedoch nicht vollständig vom Kunden definiert. Die Telefonnummer soll laut Marco eindeutig zur Wiedererkennung verwendet werden; für stabile interne Verknüpfungen wird zusätzlich kunde_id vorgeschlagen (M2-04). Bei den Standortinformationen sind Adressen noch nicht konkret genannt.
3. Beziehungen und Kardinalitäten (9)
|Nr.|Beziehung                               |Kardinalität und Bedeutung                                                                                                                                                                                          |Grundlage   | |---|----------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------| |B1 |Standort **besitzt** Tisch              |**1:n**. Ein Standort hat mehrere Tische; ein Tisch gehört zu einem Standort.                                                                                                                                       |M1-02, M1-06| |B2 |Standort **hat** Reservierung           |**1:n**. Eine Reservierung wird für einen Standort geführt; dieser hat viele Reservierungen.                                                                                                                        |M1-02, M1-12| |B3 |Kunde **tätigt** Reservierung           |**1:n**. Ein registrierter Kunde kann mehrfach reservieren; einer Reservierung wird ein Kunde zugeordnet. Bei anonymen Walk-ins ist die Pflichtzuordnung ungeklärt.                                                 |M1-02, M2-04| |B4 |Tisch **wird belegt durch** Reservierung|**1:n über die Zeit**. Ein Tisch hat nacheinander mehrere Reservierungen; für eine Reservierung wurde bisher im Beispiel ein Tisch genannt. Kombinationen mehrerer Tische für Gruppen sind noch ungeklärt.          |M1-02, M1-03| |B5 |Tisch **hat** Bestellung                |**1:n über die Zeit**. Bestellungen werden am Tisch geführt; eine Tischbelegung soll Nachbestellungen in derselben Bestellung sammeln.                                                                              |M1-05, M2-07| |B6 |Mitarbeiter **erfasst** Bestellung      |**1:n**. Eine Bestellung wird durch einen verantwortlichen Mitarbeitenden aufgenommen; ein Mitarbeitender kann viele Bestellungen erfassen.                                                                         |M1-07, M2-07| |B7 |Bestellung **enthält** Bestellposition  |**1:n**. Eine Bestellung besteht aus mehreren Positionen, einschließlich Nachbestellungen.                                                                                                                          |M2-07       | |B8 |Gericht **steht in** Bestellposition    |**1:n**. Eine Position verweist auf ein Gericht; ein Gericht kann in vielen Positionen vorkommen. Damit ergibt sich zwischen **Bestellung und Gericht eine n:m-Beziehung über Bestellposition**.                    |M2-07       | |B9 |Standort **bietet an** Gericht          |**n:m**. Ein Standort führt mehrere Gerichte; dasselbe Gericht kann an beiden Standorten angeboten werden. Die standortbezogene Angebotszuordnung muss dauerhafte Listung und temporäre Verfügbarkeit unterscheiden.|M1-05, M1-06|
Weitere fachlich erkennbare Beziehung (für die spätere Verfeinerung): Mitarbeiter und Standort stehen ebenfalls in einer n:m-Beziehung über zeitlich freigegebene Einsätze (M1-08, M2-06). Sie ist nicht als zusätzliche nummerierte Kernbeziehung aufgenommen, um das vorgegebene Umfangsziel von 6–9 Beziehungen einzuhalten. Im technischen Entwurf darf sie nicht verloren gehen.
4. Business Rules (genau 5 Regelkomplexe)
BR1 – Reservierungsbestätigung, Tischzeit und Doppelbelegung
	●	Für die Planung wird eine Tischbelegung von zwei Stunden ab Reservierungsbeginn angesetzt.
	●	Zeitlich überlappende bestätigte Reservierungen für denselben Tisch dürfen nicht zugelassen werden, unabhängig von der Reservierungsquelle.
	●	Telefonische Reservierungen werden beim Gespräch bestätigt; Online-Anfragen erst nach Prüfung und Bestätigung durch Mitarbeitende.
	●	Offen: Marco sagt „der erste kriegt ihn“; ob dabei Eingangszeit oder Bestätigungszeit zählt, ist nicht endgültig definiert.
Quellen: M1-02, M1-09, M2-02, M2-03.
BR2 – Stornierung und Freigabe bei Nichterscheinen
	●	Bei einer regulären Stornierung ab sechs Personen erfasst ein Mitarbeitender den Antrag; der Tisch bleibt bis zu Marcos Freigabe blockiert.
	●	Bei No-Show darf die Bedienung den Tisch 30 Minuten nach Reservierungsbeginn selbst freigeben.
	●	Bei einer Absage innerhalb einer Stunde vor Reservierungsbeginn darf die Bedienung den Tisch sofort freigeben; Marco muss trotzdem informiert werden.
	●	Offen: Ob diese Ausnahmen explizit auch für große Gruppen gelten, wurde nicht abschließend bestätigt; die entsprechende Abschlussfrage in M2-08 blieb unbeantwortet.
Quellen: M1-08, M1-09, M2-05.
BR3 – Gruppenmenüpflicht
	●	Bei einer Reservierung für acht oder mehr Personen muss die App das Gruppenmenü statt À-la-carte vorgeben und eine nicht regelkonforme Auswahl verhindern.
	●	Marco kann außerhalb des Systems persönlich eine Ausnahme besprechen; für die App ist kein Ausnahme-Workflow verlangt.
Quellen: M1-03, M1-10.
BR4 – Bella-Card und Rabatt
	●	Ab zehn tatsächlich erfolgten und bezahlten Restaurantbesuchen erhält ein Kunde die Bella-Card.
	●	Besuche an beiden Standorten zählen zusammen, unabhängig davon, ob der Kunde reserviert hat oder spontan kam.
	●	Die Erkennung erfolgt anhand der Telefonnummer. Bestehende Gäste dürfen nicht doppelt angelegt werden.
	●	Bei normalem À-la-carte-Verzehr werden 15 % Rabatt auf den eigenen Rechnungsanteil des berechtigten Kunden gewährt.
	●	Kein Bella-Card-Rabatt auf Gruppenmenüs und kein Rabatt auf den Anteil anderer Gäste.
Quellen: M1-04, M1-10, M2-04, M2-07.
BR5 – Rollen- und Standortberechtigungen
	●	Die Bedienung darf Bestellungen und Reservierungen nur am aktiven Einsatzstandort verwalten; ein Wechsel wird durch Marco oder einen Manager genehmigt. Sie darf sich selbst keinen anderen Standort freischalten.
	●	Ein vorübergehend versetzter Mitarbeiter (Beispiel Jens) darf während seines Einsatzes den neuen Standort bearbeiten, nicht zugleich den Heimatstandort.
	●	Nur Marco darf Sonderrabatte außerhalb der Bella-Card, große Stornierungen, Anlegen/Deaktivieren von Mitarbeitern sowie Änderungen an Gerichten und Preisen freigeben bzw. durchführen.
	●	Ein Manager darf temporäre Einsätze verwalten und Tagesberichte sehen. Für kleine Stornierungen ist die genaue Berechtigung noch ungeklärt.
Quellen: M1-08, M2-06.
5. Funktionen und Geschäftsabläufe
5.1 Reservierungen
	1.	Eine Anfrage kommt per Telefon, über eine Google-basierte Online-Möglichkeit oder durch Walk-in herein.
	2.	Das Personal erfasst bzw. prüft Standort, Gast, Personenanzahl, Datum, Uhrzeit und Tisch.
	3.	Bei Online-Anfragen wird vor Bestätigung geprüft, ob der Tisch für das geplante Zeitfenster verfügbar ist.
	4.	Status müssen mindestens die fachlich genannten Zustände angefragt, bestätigt, erschienen und nicht erschienen abbilden. Für Stornierungen sind zusätzliche Bearbeitungszustände erforderlich, darunter Stornierung beantragt.
	5.	No-Shows sind am Abend auswertbar; bei den in BR2 genannten Fällen kann der Tisch freigegeben werden.
Quellen: M1-02, M1-09, M1-12, M2-02, M2-03, M2-05.
5.2 Speisekarte, Verfügbarkeit und Bestellungen
	●	Kreuzberg und Spandau besitzen eigene Karten mit ca. 80 % Überschneidung. In Spandau fehlen Grillgerichte (z. B. Bistecca, Salsiccia und Mixed-Grill) dauerhaft.
	●	Die App unterscheidet dauerhaft nicht angeboten von heute/vorübergehend ausverkauft; die Information muss für den Service sichtbar sein.
	●	Mitarbeitende erfassen pro Bestellung strukturierte Positionen mit Gericht, Menge und Preis. Nachbestellungen werden derselben Bestellung hinzugefügt und zur Küche weitergegeben.
	●	Einzelne Positionen sind stornierbar. Falls sie bereits in der Küche oder serviert sind, muss ein Stornogrund dokumentiert werden. Ob weitere Freigaben nötig sind, wurde nicht gesagt.
	●	Die Rechnung wird aus den Positionen gebildet. Gäste können getrennt bezahlen; der Bella-Card-Rabatt darf nur auf den eigenen Anteil angewendet werden.
Quellen: M1-05, M1-06, M1-12, M2-07.
5.3 Stammgäste
	●	Bei Eingabe der Telefonnummer wird der vorhandene Kundendatensatz gefunden oder bei unbekannter Nummer neu angelegt.
	●	Jede bezahlte Restaurantvisite zählt zur standortübergreifenden Besuchszahl, gleich ob reserviert oder Walk-in.
	●	Wenn Bella-Card aktiv ist, zeigt das System dies an und berücksichtigt die Ermäßigung gemäß BR4.
Quellen: M1-01, M1-04, M1-12, M2-04, M2-07.
6. Zwei beobachtete Spannungen/Widersprüche und ihre Auflösung
> **Transparenzhinweis:** Die Interviews enthalten zwei fachliche Spannungen, die sich auflösen lassen. Ob sie mit exakt den zwei vom Kursautor absichtlich eingebauten Widersprüchen übereinstimmen, ist anhand des Gesprächs **nicht sicher feststellbar**. Daher werden sie nicht als verborgenes Modell ausgegeben.
W1 – „Gruppenmenü ist nicht verhandelbar“ vs. persönliche Stammgast-Ausnahme
	●	Aussage A: Ab acht Personen ausnahmslos Gruppenmenü; à la carte ist nicht verhandelbar (M1-03).
	●	Aussage B: Für besonders gute Stammgäste könnte Marco im persönlichen Gespräch vielleicht eine Ausnahme machen (M1-03).
	●	Nachfrage und Klärung: Marco verlangt ausdrücklich, dass die App ohne Ausnahme die Gruppenmenüpflicht durchsetzt. Persönliche Absprachen liegen außerhalb der App (M1-10).
	●	Umsetzung: Keine Ausnahmefunktion für die Pflicht im MVP. Außerhalb des Systems getroffene Sonderentscheidungen sind nicht digital abgebildet; daraus entstehende operative Konflikte bleiben ein Risiko.
W2 – „Personal nur am eigenen Standort“ vs. standortübergreifende Aushilfe
	●	Aussage A: Mitarbeitende sollen grundsätzlich nur ihren eigenen Standort bearbeiten; Aushilfen dürfen nicht ohne Weiteres alle Daten sehen (M1-08).
	●	Aussage B: Jens springt gelegentlich von Kreuzberg nach Spandau und benötigt dort die vollen operativen Rechte (M1-08).
	●	Nachfrage und Klärung: Marco oder ein Manager gibt einen temporären Einsatzstandortwechsel frei. Jens darf dann am neuen Standort arbeiten, aber währenddessen nicht gleichzeitig am Heimatstandort (M2-06).
	●	Umsetzung: Pro Mitarbeiter Heimatstandort und aktuell freigegebener Einsatzstandort; Berechtigungen folgen dem aktiven Einsatz.
Zusätzliche fachliche Präzisierung (nicht als dritter Widerspruch gezählt): Die Kurs-Kurzbeschreibung deutet eine gemeinsame Speisekarte an. Marco hat klargestellt, dass jeder Standort eine eigene Karte mit ca. 80 % Überschneidung hat (M1-05, M1-06). Ebenso wurde die zuvor unklare No-Show-Freigabe später als 30-Minuten-Regel konkretisiert (M1-09, M2-05).
7. Neue Anforderung / spätere Ausbaustufe: Catering
Die Zukunftsfrage in M1-11 ergab, dass Bella Vista Catering für Firmenevents anbietet. In M2-01 wurden die Einzelheiten vertieft. Diese Anforderung ist nicht Teil der drei priorisierten MVP-Kernfunktionen.
Für eine spätere Version zu berücksichtigen:
	●	Cateringauftrag mit Auftraggeber, Personenzahl, Veranstaltungs-/Lieferdatum, Lieferadresse, Menü und Angebotsinformationen erfassen.
	●	Cateringvarianten: Buffet, Plattenservice, fixes Menü.
	●	Auftragsstatus: angefragt, bestätigt, geliefert, bezahlt.
	●	Eigenständige Cateringpreiskalkulation: ab 30 Personen Pauschale pro Person, bei weniger als 30 Personen individuelle Kalkulation. Das ist eine bestätigte spätere Fachbedingung; sie wird hier nicht als sechster nummerierter MVP-Business-Rule-Komplex ausgegeben.
	●	Ein Kunde kann sowohl Privatgast als auch Firmenkunde sein. Kein zweiter Kundendatensatz für dieselbe Person; stattdessen Kennzeichnung im gemeinsamen Kundenstamm. Wie Firmen als eigene juristische Auftraggeber abgebildet werden, ist noch offen.
Quellen: M1-11, M2-01.
8. Priorisierung und Nicht-Ziele
|Priorität             |Umfang                                                                                                      |Herkunft           | |----------------------|------------------------------------------------------------------------------------------------------------|-------------------| |**MVP 1**             |Reservierungen, Tische, Status und No-Shows; gemeinsame Quellenübersicht und Konfliktprüfung                |M1-12, M2-03       | |**MVP 2**             |Standortabhängige Gerichte/Verfügbarkeit, digitale Bestellungen, Küchenweitergabe und Abrechnung            |M1-12, M2-07       | |**MVP 3**             |Einheitliche Kundenakte, Besuchszählung und Bella-Card                                                      |M1-12, M2-04       | |**Querschnitt im MVP**|Notwendige Zugriffsrechte auf den aktiven Standort sowie Marco-Freigaben, soweit Funktionen sie voraussetzen|M1-08, M2-05, M2-06| |**Später**            |Umfangreiche Mitarbeiter-/Schichtverwaltung, Trinkgeldauswertung                                            |M1-07, M1-12       | |**Später**            |Cateringverwaltung                                                                                          |M1-11, M2-01       |
Explizit nicht vorgesehen: Automatische Trinkgeldverteilung in der ersten Version; Marco will die Verteilung weiterhin selbst organisieren. Die App soll vor allem erfassen, wer an welchem Tisch welche Bestellung aufgenommen hat (M1-07). Ein dritter Restaurantstandort ist derzeit nicht geplant (M1-11).
9. Offene Fragen und Modellierungsentscheidungen
	1.	Reservierungskollision: Geht die zuerst eingegangene Anfrage oder die zuerst bestätigte Reservierung vor? Was passiert bei mehreren noch offenen Online-Anfragen für denselben Tisch? (M2-03)
	2.	Online-Anbindung: Bedeutet „alle Quellen in einer App“ automatische technische Übernahme aus Google oder eine manuelle Übertragung/Bestätigung? (M2-02, M2-03)
	3.	Große Gruppen: Können Reservierungen mehrere zusammengeschobene Tische umfassen? Die Relation Reservierung–Tisch muss ggf. von 1:n über die Zeit auf eine eigene Zuordnung mit mehreren Tischen erweitert werden. (M1-03)
	4.	Stornierungs-Ausnahmen: Gelten die 30-Minuten-No-Show-Freigabe und die kurzfristige Absage ausdrücklich auch für Gruppen ab sechs Personen? Die Abschlussfrage dazu blieb unbeantwortet. (M2-05, M2-08)
	5.	Managerrechte: Welche kleineren Reservierungsstornierungen dürfen Manager ohne Marco abschließen? Das Wort „vielleicht“ ist keine Berechtigungsfreigabe. (M2-06)
	6.	Bestellungen und Zahlungen: Wie werden Rechnung, Rechnungsteilung, Zahler und Zahlstatus als zusätzliche Datenobjekte abgebildet, wenn das Kernmodell nur acht Entitäten umfassen soll? Eine eigene Rechnung bzw. Zahlungszuordnung wird für die Implementierung voraussichtlich erforderlich. (M2-07)
	7.	Besuchszählung: Wie wird eindeutig festgestellt, dass ein identifizierter Gast tatsächlich gegessen und bezahlt hat, besonders bei getrennten Rechnungen und Gruppen? (M2-04, M2-07)
	8.	Telefonnummer: Wie werden Nummernwechsel, fehlende Telefonnummern und mehrere Gäste mit gemeinsamer Telefonnummer behandelt? Marco verlangt Telefon als eindeutiges Suchmerkmal, hat diese Fälle aber nicht erläutert. (M2-04)
	9.	Gerichtspreise: Gelten Preise für dasselbe Gericht an beiden Standorten immer gleich? Der Kunde hat nur die unterschiedlichen Angebote, nicht die vollständige Preiszuordnung geklärt. (M1-06)
	10.	Catering-Kunden und -Preise: Wie werden Firmen als Auftraggeber geführt und wie wird der individuelle Preis unter 30 Personen bestimmt? (M2-01)
	11.	Küchenworkflow: Welche Zustände und Empfangsbestätigungen braucht die Küche für Bestellpositionen? Die Weitergabe ist gefordert, aber nicht technisch/fachlich im Detail definiert. (M1-05, M2-07)
10. Nachvollziehbarkeit und nächster Umsetzungsschritt
	●	Die Kundengespräche liefern die fachliche Anforderungserhebung; technische Datenbanktabellen, Frameworkwahl und detaillierte Implementierung erfolgen erst im späteren Entwicklungsschritt.
	●	Offene Fragen dürfen nicht als bestätigte Anforderungen ausgegeben werden. Für einen Prototyp sollten technische Annahmen ausdrücklich dokumentiert und vor produktivem Einsatz fachlich abgestimmt werden.
	●	Bei der App-Entwicklung wird empfohlen, zunächst ein Datenmodell und Tests für die drei priorisierten Kernprozesse zu erstellen: Reservierungskollision, Bestellung/Rechnung und Bella-Card-Berechnung. Die fünf BR-Komplexe bilden die Grundlage für Akzeptanztests.