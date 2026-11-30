# _KONTEXT.md — Persönlicher Wissenskontext Michael Fauler

> Generiert: 2026-05-07, aktualisiert: 2026-11-30 | Quelle: Obsidian-Vault (Berufsbilder/, SOFL/, DA/Diagnostik/)
> Verwendung: Kontextdatei für Claude.ai Web/Android über `web_fetch`

---

## Persona

**Michael Fauler** ist Facharzt für Physiologie mit Weiterqualifikation in Datenwissenschaften. Er arbeitet als medizinischer Lehrer im deutschsprachigen Raum, primär für MT-Berufe (MTF, MTR, MTL), zusätzlich für ATA, DA, SLT und Studierende der Humanmedizin. Lehrgebiete: Funktionsdiagnostik, Physiologie, HNO, Neurologie, Statistik/Datenanalyse, Sonographie/Echokardiographie. Didaktische Klammer: SOFL (Störungsbildorientierte Funktionslehre). Projekt-Hauptachse: PiCA (Physiologisch-integrierte Curriculums-Architektur), bestehend aus PPMs, Kaskaden, Illness Scripts und Variablen.

**Status der Konzepte:** Alle hier gespiegelten Dokumente (Berufsbilder, Trias der Befundkategorien, SOFL, PiCA, Typologische Achsen, Rechtsrahmen) sind eigene Entwicklungsarbeiten von Michael Fauler und geben seine Sicht wieder. Sie sind an seiner Institution, der Akademie für Gesundheitsberufe am Universitätsklinikum Ulm, nicht eingeführt oder beschlossen. Eine Besprechungsreihe zur Curriculumplanung der Schulen MTL, MTR und MTF ab September 2026 ist der erste Schritt, diese Sicht zur Diskussion zu stellen und umzusetzen. Wo die Dokumente „vorhanden" oder „umgesetzt" sagen, sind Entwürfe des Verfassers gemeint, nicht der Unterrichtsbetrieb.

---

## Kommunikationspräferenzen

- Deutsch, Niveau Facharzt für Physiologie
- Knapp, präzise, vollständig durchargumentiert
- Aufzählungen als Bullet-Points bei längeren Erklärungen
- Quellen für kritische medizinisch-physiologische Aussagen; Quellen müssen tatsächlich existieren (sonst markieren)
- Abweichende quellenunabhängige Antwort kennzeichnen, wenn die Quelle ein anderes Ergebnis liefert
- Keine Emojis
- Semicolons sparsam
- Nicht-übliche Abkürzungen bei Erstnennung erläutern

---

## Begriffsregelung — Trias der Befundkategorien (v0.2)

Konsistent in allen Berufsbild-Dokumenten:

- **Fachbefund** — Standardbegriff für das MT-eigene, fachlich begründete, qualitätsgesicherte Untersuchungsergebnis
- **Kategorialbefund** — Synonym mit epistemologischer Zuspitzung (wenn Trias-Zugehörigkeit betont wird)
- **Vorbefundung** — Tätigkeitsbegriff der MTF nach § 5 Abs. 3 MTBG (nicht Ergebnisbegriff)
- **Vorbefund** — nur in MTBG-Bezug oder überlieferter Sprache; sonst durch Fachbefund ersetzen
- Profession-spezifische Praxissprache erlaubt: Bildbefund (MTR), Funktionsbefund (MTF), Laborbefund (MTL)
- **Trias-Vollform (kurz)**: "struktureller / kompositorischer / funktioneller Fachbefund"
- **Trias-Vollform (präzise)**: "strukturell-morphologischer / kompositorisch-stofflicher / funktionell-dynamischer Fachbefund"
- Trennung Tätigkeit ↔ Ergebnis: Vorbefundung (MTF-Tätigkeit) → funktioneller Fachbefund (Ergebnis)
- **Validierung** (MTL, § 5 Abs. 1 MTBG) ist gestuft: technische und biomedizinische Validation sind MTL-Aufgabe und enden mit der Freigabe des Laborberichts (Anlage 1 I.1.j MTAPrV), die klinische Validation ist ärztlich
- Zwei Begriffsregeln seit 2026-10-25, festgelegt in § 3 des Eingangsmoduls zur Fragestellung; sie gelten dort und im Prüfprotokoll der MTF, die Verfahren-Regel auch in Abschnitt 6.1 der MT-Familie-Synthese:
  - **Vorbefund** bleibt der Vorbefundung der MTF vorbehalten (Anlage 3 MTAPrV, Kompetenzbereich I lit. m); der Befund einer früheren Untersuchung heißt **früherer Befund**
  - **Verfahren** entfällt alleinstehend. Gemeint ist die **Untersuchung** (was angefordert, durchgeführt und befundet wird), die **Messung** (der einzelne Messvorgang) oder die **Untersuchungsmethode** (Prinzip und Grenzen); in festen Namen und Normzitaten bleibt „Verfahren“ stehen

---

## Trias der Befundkategorien — Zentrale These

**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/sofl/trias-der-befundkategorien.md

Die drei MT-Berufe sind idealtypisch über die epistemologische Kategorie ihres Fachbefunds bestimmt:

### Strukturell-morphologisch (MTR im Idealtyp)
- Frage: Wo befindet sich was, in welcher Form, mit welchen räumlichen Eigenschaften?
- Epistemologische Kategorie: räumlich-statisch
- Untersuchungsobjekt: anatomische Form, Lage, Dichte, Signalverhalten, räumliche Beziehungen
- Antwortform: räumliche Beschreibung, Schichtbild, Volumenrekonstruktion
- Zeitlogik: Schnittbild eines Zustands; Verlauf nur durch Wiederholung
- Historische Tradition: Morgagni (Sitz der Krankheiten), Bichat (Gewebepathologie), Virchow (Zellularpathologie)
- Fehlattribution: strukturelle Auffälligkeit → suggeriert funktionelle Konsequenz ohne Nachweis

### Kompositorisch-stofflich (MTL im Idealtyp)
- Frage: Was ist in der Probe enthalten und in welcher Menge oder Form?
- Epistemologische Kategorie: punktuell-stofflich
- Untersuchungsobjekt: stoffliche Zusammensetzung, Konzentration, Aktivität, Anwesenheit; zellulär-morphologisch in Histologie/Zytologie
- Antwortform: quantitative oder semiquantitative Aussage über Probenstatus zum Entnahmezeitpunkt
- Zeitlogik: Momentaufnahme; Verlauf nur durch Wiederholung; Sonderfall: integrative Parameter (HbA1c)
- Historische Tradition: Folin, Van Slyke, Astrup (Klinische Chemie); Pasteur, Koch (Mikrobiologie)
- Fehlattribution: Momentaufnahme → suggeriert Dauerzustand ohne Verlaufsbezug

### Funktionell-dynamisch (MTF im Idealtyp)
- Frage: Wie verhält sich ein Organsystem in seiner Funktion in Ruhe, im zeitlichen Verlauf, unter Belastung oder Provokation?
- Epistemologische Kategorie: zeitlich-dynamisch
- Untersuchungsobjekt: Antwortcharakteristik, Regelverhalten, Belastbarkeit, Provokationsantwort, Periodizität
- Antwortform: Beschreibung der Antwortdynamik; als Signalkurve, Spektrum, Frequenz-Zeit-Verlauf
- Zeitlogik: Zeit als konstitutives Element; ohne zeitlichen Verlauf kein funktioneller Fachbefund
- Historische Tradition: Claude Bernard (Milieu intérieur), Walter Cannon (Homöostase), Hans Selye (Adaptationssyndrom)
- Institutionell: Klinische Physiologie (Skandinavien seit 1954) als ärztliche Heimat der funktionellen Befundkategorie
- Fehlattribution: funktionelle Auffälligkeit → suggeriert strukturelle Ursache ohne Nachweis

### Kategoriale Hybridität
Praxisorganisation folgt der Modalität, nicht der epistemologischen Kategorie:
- fMRT, kardiale MRT, Stress-Perfusions-MRT: modalitätenseitig MTR, epistemologisch funktionell
- Dynamische Funktionstests im Labor (oGTT, ACTH-Test): modalitätenseitig MTL, epistemologisch funktionell
- In Skandinavien: funktionelle Bildgebung und Nuklearmedizin der Klinischen Physiologie zugeordnet
- Sonographie als innerhalb der Modalität gespaltene Kategorie (B-Bild strukturell, Doppler und Echokardiographie funktionell): ausgearbeitet im ToDo „Sonographie in der MTR-Ausbildung" (siehe unten), im Trias-Dokument noch nicht eingearbeitet

### Ärztliche Diagnose als Synthese
- Die ärztliche Diagnose ist die Integration aller drei Befundkategorien zu einer kohärenten Krankheitsvorstellung
- Keine MT-Profession kann diese Syntheseleistung ersetzen
- Der Wert des Fachbefunds liegt in seiner kategorialen Reinheit

**Institutionalisierung der Klinischen Physiologie (Skandinavien):**
- Schweden: 1954 als unabhängige Disziplin, seit 2008 Subspezialität der Radiologie
- Dänemark: 1982 Klinische Physiologie und Nuklearmedizin zusammengelegt; 2019 bereits 15 Kliniken
- Finnland: Spezialität ab 1960er Jahren
- Norwegen: ab 1970er Jahren
- Gemeinsame Heimat: Scandinavian Society of Clinical Physiology and Nuclear Medicine (gegr. 1965); Zeitschrift Clinical Physiology and Functional Imaging

---

## SOFL — Störungsbildorientierte Funktionslehre

**SOFL** ist die didaktische Operationalisierung der funktionell-dynamischen Befundkategorie. Sie strukturiert Unterricht um funktionelle Zustandsbilder und Regelkreis-Störungen herum.

### Krankheitsprozess-Definition
**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/sofl/krankheitsprozess-definition.md

Ein **Krankheitsprozess** ist eine zeitlich geordnete, mechanistisch gekoppelte Veränderung eines Funktionssystems oder mehrerer gekoppelter Funktionssysteme, durch die sich:
- die Struktur oder Topologie des Systems (Klasse 1)
- Parameter oder adaptive Eigenschaften (Klasse 2)
- Betriebsregime, Eingänge oder Randbedingungen (Klasse 3)
- Attraktor- oder Stabilitätsstruktur (Klasse 4)

so verändern, dass pathologische Zustände, klinisch relevante Störungsbilder, persistierende Fehlfunktionen oder rezidivierende pathologische Regime entstehen, aufrechterhalten oder verstärkt werden.

**Vier Klassen krankheitsprozesshafter Veränderungen:**
- Klasse 1 — Struktur- oder Topologieänderung: neue/entfallende Prozesseinheiten oder Kopplungen (Embolus, Tumor, Denervierung, Shunt, Barrierebruch)
- Klasse 2 — Parametrische/adaptive Veränderung: Compliance-, Leitfähigkeits-, Fibrose-, Hypertrophie-Änderungen; chronisches Remodeling. Zwei Wege (Abschnitt 4.2, seit 2026-10-25): strukturell getragen (materieller Umbau) oder erlernt (dauerhaft verschobene Gewichtung, Erwartung oder Sollwert); die Grenze zu Klasse 3 ist zeitlich (an die auslösende Lage gebunden = Klasse 3, dauerhaft eingeschliffen = Klasse 2); nur die strukturell getragene Form heißt organisch
- Klasse 3 — Betriebsregime-/Inputänderung: akuter Stress, Hypoxie, Volumenmangel, veränderte Sollwerte; keine primäre Strukturänderung
- Klasse 4 — Attraktor-/Regime-/Stabilitätswechsel: epileptische Anfälle, Rhythmusstörungen, paroxysmale Episoden, pathologische Grenzzyklen

**Hierarchie:** Krankheitsprozess → PPM-Netzwerk → PPM → Kaskaden

**Kaskade:** lineare, gerichtete, azyklische Sequenz (DAG-Ast): Trigger → Zwischenzustände → terminaler Output; keine Rückschleifen innerhalb einer Kaskade.

**PPM (Pathophysiologisches Prozess-Modul):** modulare Komposition aus Kaskaden; darf Zyklen enthalten (negativer/positiver Feedback durch Kaskadenverkopplung).

**MPM (Mechanistic Physiology Model):** der mechanistische Modell-Layer des PiCA-Rahmenwerks neben PAO und PCO. Er bildet die latenten physiologischen Zusammenhänge zwischen Zustandsgrößen, Observables und Symptomen formal ab, PPMs sind seine modularen Bausteine (Ergänzung der Fassung vom 2026-05-14).

Weitere Abschnitte der Fassung vom 2026-05-14: Minimalstruktur einer Krankheitsprozessbeschreibung, Krankheitsprozess und mathematische Modellierung, Modellierungsvorschrift aus einer Krankheitsprozessbeschreibung, formale Darstellungslogik für PPM, Abgrenzungen, heuristische Leitregeln, kompakte Arbeits- und Modellierungsdefinition für Skills und Agenten, Kurzbeispiele. Abschnitt „Stand und Änderungen“ seit 2026-10-25.

### Systemtheoretische Abgrenzung
**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/sofl/systemtheoretische-abgrenzung.md

- **Strukturelle (organische) Störungen**: primär Klasse-1-Prozesse und strukturell getragene Klasse-2-Prozesse; eine erlernte Parameteränderung ist Klasse 2, aber nicht organisch (seit 2026-10-25, vorher galt Klasse 2 insgesamt als organisch)
- **Funktionelle Störungen**: primär Klasse-3- und Klasse-4-Prozesse (Betriebsregime, Attraktorwechsel); "funktionell" ≠ "ohne biologische Grundlage", sondern: primär durch Zustandsdynamik, Regulation oder Attraktorwechsel erklärbar ohne primäre Strukturreorganisation
- **Psychogene Störungen**: Unterform funktioneller Störungen des Gehirns, bei der interne Repräsentations-, Bewertungs- und Wahrnehmungsprozesse pathogen wirksam werden (Klasse 3 oder 4 im neuronalen Funktionssystem)
- **Übergänge**: primär funktionell → sekundär strukturell (chronische Überlastung → Remodeling); primär strukturell → sekundär funktionell (Narbe → Arrhythmieneigung)
- **Modellbegriff und klinischer Begriff „funktionell“ sind nicht deckungsgleich** (seit 2026-10-25): Der epileptische Anfall ist im Modell funktionell (Klasse 4), klinisch nicht; der funktionelle (dissoziative) Anfall ist beides. In der Modellierung gilt der Modellbegriff, in klinischer Bezeichnung, Fachbefund und Unterricht über Krankheitsbilder der klinische; wo beide vorkommen, wird gesagt, welcher gemeint ist
- **„psychogen“** bleibt Modellkategorie (interne Repräsentations-, Vorhersage-, Bewertungs- und Kontrollprozesse kausal zentral), wird aber nicht als klinische Bezeichnung verwendet; Bezug ist die DGN-Leitlinie Funktionelle Bewegungsstörungen (AWMF 030/148, Empfehlung 13), im Dokument als nicht am Volltext geprüft gekennzeichnet

### Variablen in physiologischen Systemen
**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/sofl/variablen-in-physiologischen-systemen.md

- **Strukturmerkmale**: Stoffmengen, Konzentrationen, Dichten, Längen, Volumina, Masse, Verbindungen, Elastizitätsmodul
- **Zustandsmerkmale**: Kraft, Beschleunigung, Geschwindigkeit, Position, abgeleitet: Druck, Fluss
- Variablen können beobachtbar oder latent, real oder virtuell/abstrakt sein
- **Abstrakte Variablen**: definieren sich über ein Beobachtungsmodell (Messmodell); virtuelle latente Zustandsvariablen ohne reales strukturelles Korrelat im vereinfachenden Modell (z. B. Sollwerte in Ersatzschaltungen)

### Unterrichtsstruktur und Methodik der Krankheitslehre (Herleitung aus SOFL und PiCA)
**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/sofl/unterrichtsstruktur-und-methodik-der-krankheitslehre.md

Entwurf vom 2026-07-09. Leitet aus SOFL, PiCA und lernpsychologischer Evidenz eine Grundstruktur und Methodik für den Unterricht in der Krankheitslehre der Gesundheitsfachberufe ab (im Dokument genannt: MTF, MTR, MTL, ATA und angrenzende Profile; MTL seit 2026-09-17). Die Prinzipien gelten für alle drei MT-Schulen; die Operationalisierung für die kompositorisch-stoffliche Befundkategorie der MTL (Störungsbild auf der Probenebene, Total Testing Process als Prozessmodell) ist noch zu schaffen.

- **Acht Grundprinzipien**: P1 Modell vor Katalog (Lerngegenstand ist das generative Störungsmodell, nicht die Entitätenliste) · P2 Normalfunktion zuerst (das gesunde Regelkreismodell als Prüfsubstrat für das Bewerten) · P3 Mechanistische Kausalität als Retentionsanker (Befunde werden aus dem gestörten Modell abgeleitet, nicht als Liste gelernt) · P4 Explizite Wissensordnung (Sicherheitskern und Referenzmodell intern, breite nosologische Extension als Werkzeug- und Nachschlagekompetenz) · P5 Geführter Schemaaufbau mit Fading (worked examples, keine ungeleitete Entdeckung bei Novizen) · P6 Exemplarische Verdichtung an wenigen Fokus-Störungsbildern · P7 Konsolidierung durch desirable difficulties (Retrieval, Spacing, Interleaving) · P8 Alignment auf Zielstufe und Rollengrenze (die Handlungsgrenze bestimmt die Tiefe)
- **Makro-Ebene**: Curriculum-Architektur entlang von Funktionssystemen, spiralförmig und interleaved
- **Mikro-Ebene**: pro Störungsbild eine Sieben-Schritt-Sequenz auf den PiCA-Layern: 1 Normalfunktion und Regelkreis · 2 Angriffspunkt und Störungsklasse · 3 Mechanistische Folgeableitung (Kaskaden, PPM) · 4 Befund- und Symptomableitung als Outputs des gestörten Modells · 5 Diagnostische Charakterisierung (OPA/EPA, Task Outcome Variable) · 6 Handlung, Sicherheit, Rolle (Sicherheitskern, Eskalation, Handlungsgrenze) · 7 Retrieval und interleaved Transfer
- **Prüfung und Assessment**: Modellidentifikation prüfen, Miller-Stufen Shows how und Does, Sicherheitskern geschlossen abfragen
- Instanziierung am Beispiel der obstruktiven Ventilationsstörung, Grenzen und Evidenzstatus ausgewiesen, Quellen evidenzgraduiert

### Wissensordnung unter KI — Need-to-know, Nice-to-know und Taxonomieverlagerung
**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/sofl/wissensordnung-unter-ki.md

Entwurf vom 2026-07-09. Fragt, welches deklarative Fundament die Fachkraft internalisieren muss, wenn Nachschlagewissen jederzeit verfügbar ist. Geltungsbereich seit 2026-09-17 MTF, MTR, MTL und ATA, für die MTL mit demselben Vorbehalt wie bei der Unterrichtsstruktur.

- **Zwei-Achsen-Modell**: die funktionale Rolle eines Wissensinhalts (Bewertungs-Referenzmodell, Sicherheitskern) ist etwas anderes als seine Extension (breite nosologische Fläche)
- **Cognitive-Load-Fundierung**: Encapsulation als Kompressionsmechanismus, der explizit erworbenes Kausalwissen voraussetzt
- **Kriterien**: rezitationspflichtig (need-to-know, intern) sind Referenzmodelle und Sicherheitskern (red flags, kritische Werte), auslagerbar (nice-to-know, extern) sind Einzelfalldetails, seltene Entitäten, nachschlagbare Parameter und breite nosologische Extension. Die Zuordnung ist rollenrelativ: die Handlungsgrenze der Fachkraft gegenüber der ärztlichen Verantwortung definiert die Grenze
- **Reduktionshebel**: exemplarisches Lernen an Fokusmodellen. Die Verlagerung auf höhere Taxonomieebenen ist Umschichtung, nicht Reduktion
- **Kognitive Anforderungen**: die höheren Stufen sind nicht per se intelligenzlimitiert, werden aber schwieriger, wenn das Fundament fehlt. Nicht vollständig kompensierbare Restkomponente, sicherheitskritische didaktische Schlussfolgerung
- Handlungsleitlinien, Bezug zu SOFL und PiCA, Grenzen und offene Fragen, Quellen mit Evidenzgraduierung

### Fragestellung an die Funktionsdiagnostik — Eingangsmodul zum Prüfprotokoll (v0.3, 2026-10-25)
**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/sofl/fragestellung-an-die-funktionsdiagnostik.md

Legt fest, wann eine Fragestellung an die Funktionsdiagnostik korrekt ist und wie die MTF eine Anforderung in eine Funktionsfrage übersetzt. Gestaltet Phase 1 (Auftragsverstehen) und den Prüfpunkt „passt die Untersuchung zur Fragestellung“ der Phase 2 des 6-Phasen-Modells aus. Grundlagenkurs, Neurologie und HNO der MTF sollen sich an seinen Begriffen ausrichten.

- **Kernaussage**: Korrekt ist eine Fragestellung, deren vollständige Antwort ein kategorial reiner funktioneller Fachbefund sein kann. Der Zweck darf nosologisch sein (§ 5 Abs. 5 MTBG); korrekt heißt „in eine Funktionsfrage übersetzbar“, nicht „ohne Verdachtsdiagnose“
- **Zwei Ebenen**: Ebene 1, Zweck der klinischen Frage (ärztlich): Klärung eines Verdachts, Nachweis ohne Beschwerden, Verlauf, Prognose, Ausgangsbefund und Begutachtung. Der Zweck legt den Bezug fest; die Dringlichkeit folgt aus der klinischen Lage, nicht aus dem Zweck; die Therapiefrage ist kein eigener Zweck. Ebene 2, Merkmale der Funktionsfrage (Beschreibung des Störungsbilds, beantwortet vom Fachbefund): Funktionssystem, Ort, Art, Ausmaß, Zeitverhalten, Bezug, Untersuchungsmethode
- **Stehende Fragen**, die jede Untersuchung beantwortet, auch ohne Anforderung: Sicherheit (Warnzeichen erkennen und melden, eine laufende Provokation sofort beenden; die Bewertung ist ärztlich) und Messqualität (vollständig MTF)
- **Lesart als Systemidentifikation**: Funktionssystem und Art entsprechen der Modellstruktur, Ort und Ausmaß der Parameterschätzung, Zeitverhalten unter Provokation der Versuchsplanung, Untersuchungsmethode dem Messmodell
- Weitere Abschnitte: Kriterien einer korrekten Fragestellung, Übersetzung typischer Anforderungen, Ablauf des Auftragsverstehens, Muster einer vollständigen Anforderung, didaktische Umsetzung, offene Fragen

### Prüfprotokoll zur modellbasierten Plausibilitätskontrolle in der MTF-Funktionsdiagnostik (v0.9, 2026-10-25)
Nicht im Spiegel enthalten (Stand 2026-11-30), weil das Dokument aus einem Ausbildungsfall abgeleitet ist und Fallmaterial wiedergibt. Inhalt laut Gliederung: Notwendigkeit (rechtlicher Auftrag, Erkenntnistheorie, Patientensicherheit, Messqualität, didaktische Lücke), Designprinzipien, Architektur in Stufen mit Bewertungsskala und Bezug zum 6-Phasen-Modell, Module Widerspruchsroutine, Erwartungsmatrix und Signalprüfung am Beispiel ENG, Anwendungsbeispiel Lagerungsprüfung bei Verdacht auf BPLS. Das Eingangsmodul ist sein Eingang: Aus der Funktionsfrage baut Stufe 0 den Erwartungsraum.

---

## Funktionsorientierte Medizin

**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/diagnostik/funktionsorientierte-medizin.md
**Diagnostik-Ansätze:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/diagnostik/fundamentale-ansaetze-der-diagnostik.md

### Zwei fundamentale Ansätze der Diagnostik
1. **Mustererkennung** — Nachweis eines krankheitsbildtypischen Phänotyps; benötigt nosologische Beschreibung und Klassifikation von Krankheitsentitäten
2. **Modellidentifikation** — Störungsbildbeschreibung und -analyse basierend auf einem Krankheitsmodell; benötigt die Abbildung von Krankheitsprozessen, Störungsketten, Anpassungsreaktionen und deren Wechselwirkungen mit normalen Körperfunktionen

### Störungsbild-orientiertes vs. Krankheitsbild-orientiertes Denken
- **Krankheitsbild-orientierter Ansatz**: nicht direkt patientendaten-bezogen, sondern **populationsdaten-bezogen**. Patientendaten dienen der statistischen Zuordnung eines Populationsdaten-Mittels. Führt eine Verzerrung (biasing) ein: das weitere Vorgehen wird von Erkenntnissen über das Populationsmittel bestimmt, nicht über den Patienten selbst. Entspricht System-1-Denken ohne mehrschichtige Wissensstrukturierung (encapsulated knowledge).
- **Störungsbild-orientierter Ansatz**: Das Metawissen der Modellstruktur wird aus Populationsdaten konstruiert, aber die Anpassung quantitativer Ausprägung erfolgt patientenzentriert. Beinhaltet:
  - Identifikation des/der klinisch relevanten Funktionssysteme (Was ist gestört?)
  - Patientendaten-bezogene quantitative Identifikation von Parametern und Zustandsgrößen — Identifikation des Zustandsbilds (Wie ist es gestört?)
  - Planung des diagnostischen Workflows einschließlich dynamisches Verhalten / physiologisches Regime (Womit kann die Störung charakterisiert werden?)
- **Störungsbilddiagnose** statt nosologischer Diagnose: z. B. "diastolische Dysfunktion" statt "diastolische Herzinsuffizienz" — bringt klinisch relevante Aspekte eines Funktionsproblems funktionsbezogen zum Ausdruck

---

## Berufsbild-Übersichten

### MTF — Medizinische Technolog:in für Funktionsdiagnostik
**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/berufsbild-mtf.md

- **Leitbild**: Profession der funktionell-dynamischen Befundbeschreibung; erstellt eigenverantwortliche Fachbefunde (Praxissprache: Funktionsbefunde) über das funktionelle Verhalten von Organsystemen in Ruhe, im Verlauf, unter Belastung und Provokation
- **Befundkategorie**: funktionell-dynamisch; kategorial unterschieden von MTR (strukturell) und MTL (kompositorisch)
- **Gesetzliche Grundlage**: MTBG § 5 Abs. 3; vorbehaltene Tätigkeiten: Funktionsdiagnostik in Kardiologie, Angiologie, Pneumologie, HNO, Neurologie; gesetzlich verankerte Vorbefundung als Tätigkeit (Ergebnis: funktioneller Fachbefund)
- **Bereiche**: Ruhe-/Belastungs-EKG, Langzeit-EKG/RR, Spiroergometrie, Echokardiographie, Gefäßsonographie, Spirometrie, Bodyplethysmographie, Diffusionskapazität, Schlafdiagnostik (Polysomnographie), Audiometrie (OAE, BERA), Vestibularisdiagnostik, EEG, Evozierte Potenziale, EMG/ENG, neurovaskuläre Sonographie
- **Reasoning-Modi**: dynamisch-zeitlich (Antwortcharakteristik, Verlauf), regelkreis- und systemorientiert, signal- und messwertorientiert, funktionell-physiologisch, prozedural-methodisch, präanalytisch-plausibilisierend
- **Berufseigene Bewertungstätigkeit**: Vorbefundung nach § 5 Abs. 3 MTBG; Ergebnis: funktioneller Fachbefund (kategoriale Beschreibung der funktionellen Antwortdynamik, keine klinische Diagnose)
- **International**: UK BSc Healthcare Science (Cardiac/Respiratory/Sleep/Neurophysiology); USA AAS/BSc + ARRT/ASET-Zertifikate; skandinavische Klinische Physiologie als institutionelle Heimat der funktionellen Befundkategorie
- **Akademisierungsstand**: Deutschland schulisch; UK und weite Teile Europas BSc-Standard
- **Didaktische Heimat**: SOFL; Reasoning-Sprache: Sonographic Reasoning Method (Thoirs), ASET-Stufenmodell
- **Rechtsrahmen der Ausbildung**: eigenes Dokument „MTF — Rechtsrahmen und curriculare Freiheit" (siehe unten)
- **Konzeptmodule**: Eingangsmodul zur Fragestellung (v0.3) und Prüfprotokoll zur modellbasierten Plausibilitätskontrolle (v0.9), siehe SOFL
- **Berufliche Sozialisation**: Bezugsdokument „Berufssozialisation in der MT-Familie" (siehe unten), gilt ebenso für MTR und MTL

### MTR — Medizinische Technolog:in für Radiologie
**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/berufsbild-mtr.md

- **Leitbild**: Profession der strukturell-morphologischen Befundbeschreibung; erstellt Fachbefunde über räumliche Anatomie, Lage, Form, Dichte und Signalverhalten anatomischer Strukturen; Strahlenschutz und Dosimetrie als Querschnittsverantwortung
- **Befundkategorie**: strukturell-morphologisch im Idealtyp; funktionelle Bildgebung (CMR, fMRT, Stress-Perfusion, Nuklearmedizin) als kategoriale Hybridität (modalitätenseitig MTR, epistemologisch funktionell)
- **Gesetzliche Grundlage**: MTBG § 5 Abs. 2; Strahlenschutzgesetz (StrlSchG) und StrlSchV als verbindliche Zusatznorm; vorbehaltene Tätigkeiten: radiologische Diagnostik, Strahlentherapie, Nuklearmedizin, Dosimetrie
- **Bereiche**: konventionelles Röntgen, Mammographie, CT, MRT (inkl. CMR, fMRT), Angiographie/Intervention, PET-CT/PET-MRT, Strahlentherapie (IGRT, Adaptive RT), Nuklearmedizin (SPECT, PET, Radionuklidtherapie)
- **Reasoning-Modi**: bild- und mustererkennungsorientiert, anatomisch-topografisch, protokoll- und gerätetechnisch, strahlenphysikalisch; in moderner Bildgebung zunehmend funktionell-physiologisch
- **Besonderheit Zeitarchitektur**: doppelt — in der Diagnostik punktuell, in der Strahlentherapie längsperspektivisch über Wochen mit täglichen Kontakten
- **Berufseigene Bewertungstätigkeit**: Beurteilung der Qualität der Ergebnisse (gesetzlich verankert); international PIE/PCE (Preliminary Image Evaluation/Preliminary Clinical Evaluation) und Reporting Radiographer als advanced-practice-Erweiterung
- **Normativer Keim einer Erkennungs- und Eskalationskompetenz**: MTAPrV Anlage 2, Kompetenzbereich I Nr. 1 b, verlangt, dass MTR diagnostische Abweichungen von Normbefunden erkennen, die eine Rücksprache mit dem ärztlichen Dienst notwendig machen. Seit v0.3 (2026-09-16) im Berufsbild eingearbeitet, als Erkennungs- und Eskalationskompetenz unterhalb der Vorbefundung, nicht als Befundungskompetenz. Die Sonographie-Bausteine des ToDos „Sonographie in der MTR-Ausbildung" (siehe unten) sind noch nicht eingearbeitet
- **International**: UK BSc Diagnostic/Therapeutic Radiography (HCPC, SCoR); USA AAS/BSc R.T.(R) + ARRT-Postprimary-Zertifikate; DACH: Österreich und Schweiz vollakademisiert
- **Reasoning-Modelle**: Lundvall 3-Phasen-Modell (planning, image production, evaluation); dual-process theory mit cognitive continuum; SCMR Levels 1-3
- **Kompetenzbereiche**: Anlage 2 MTAPrV hat fünf Kompetenzbereiche, Reflexion und berufliches Selbstverständnis stehen dort im Bereich V (bei MTL und MTF im Bereich IV)

### MTL — Medizinische Technolog:in für Laboratoriumsanalytik
**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/berufsbild-mtl.md

- **Leitbild**: Profession der kompositorisch-stofflichen Befundbeschreibung; beantwortet die Frage "Was ist in welcher Menge in der Probe?". Die verbreitete Angabe, 60 bis 70 Prozent aller medizinischen Diagnosen beruhten auf Laborbefunden, geht auf Forsman (1996) zurück und ist nicht belastbar (im Berufsbild seit v0.3 so gekennzeichnet: Forsman führt keine Daten an, spätere Untersuchungen streuen je nach Definition zwischen etwa 35 und 66 Prozent)
- **Befundkategorie**: kompositorisch-stofflich im Idealtyp; dynamische Funktionstests (oGTT, ACTH-Test, Wasserdeprivationstest) als kategoriale Hybridität; HbA1c und integrative Parameter als Sonderfall der Zeitintegration
- **Gesetzliche Grundlage**: MTBG § 5 Abs. 1; RiliBÄK (verpflichtend über MPBetreibV); DIN EN ISO 15189 als Goldstandard; Transfusionsgesetz, Infektionsschutzgesetz, Gendiagnostikgesetz
- **Bereiche**: Klinische Chemie, Hämatologie, Hämostaseologie, Immunhämatologie/Transfusion, Mikrobiologie, Virologie, Histologie, Zytologie, Immunologie, Molekularbiologie (PCR, NGS), Toxikologie, Durchflusszytometrie
- **Reasoning-Modi**: präanalytisch-plausibilisierend (häufigste Fehlerquelle 60-70%), analytisch-methodisch, postanalytisch-pattern-matching, mikroskopisch-mustererkennend, statistisch-qualitätsgesichert (Levey-Jennings, Westgard, Sigma)
- **Berufseigene Bewertungstätigkeit**: Validierung (§ 5 Abs. 1 MTBG), gestuft in technische Validation (methodische Ebene) und biomedizinische Validation (Longitudinal- und Transversalbeurteilung unter Berücksichtigung des Patientenstatus); beide sind MTL-Aufgabe bis zur Freigabe des Laborberichts (Anlage 1 I.1.j MTAPrV; Kachler, MTA Dialog 2006), die klinische Validation ist ärztlich; Ergebnis: kompositorischer Fachbefund. Korrigiert in v0.3 (2026-09-16): v0.2 hatte die biomedizinische Validation der ärztlichen Seite zugeschrieben
- **International**: UK BSc Biomedical Science (HCPC, IBMS) + IBMS Specialist Diplomas; USA BSc MLS (NAACLS, ASCP) + ASCP Specialist-Zertifikate; DACH: Österreich und Schweiz vollakademisiert; CLIA-Komplexitätsmodell USA
- **Reasoning-Modelle**: Total Testing Process (TTP) nach Lundberg/Plebani ("brain-to-brain loop"), in ISO 15189 verbindlich verankert; statistisch-qualitätsgesicherte Reasoning-Sprache (Westgard, Six Sigma)
- **Besonderheit**: Kein direkter Patientenkontakt; "Patient hinter der Probe" als didaktische Grundhaltung

### ATA — Anästhesietechnische Assistenz
**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/berufsbild-ata.md

- **Leitbild**: Profession der perioperativen funktionell-dynamischen Patientenüberwachung und anästhesiologischen Verfahrensassistenz; therapeutisch-überwachend, nicht diagnostisch; Output: kontinuierliche Verlaufsdokumentation und Eskalation, kein Fachbefund im Sinne der MT-Trias
- **Epistemologische Position**: außerhalb der MT-Trias, aber konzeptuell anschlussfähig an die funktionell-dynamische Befundkategorie; geteiltes mentales Modell mit MTF (Regelkreise, Antwortcharakteristiken, Pharmakodynamik); geteilte didaktische Heimat in SOFL
- **Gesetzliche Grundlage**: ATA-OTA-G (in Kraft 1.1.2022); ATA-OTA-APrV; kein Vorbehaltsaufgabenkatalog (anders als MTBG)
- **Phasenstruktur**: präoperativ (Arbeitsplatz-Check, WHO-Checkliste, Monitoring-Anlage) → intraoperativ (Assistenz Narkoseeinleitung/Intubation, kontinuierliches Vital-/Anästhesietiefe-Monitoring, Medikamentenanwendung auf Anordnung) → postoperativ/AWR (Übernahme SBAR, Schmerzassessment, PONV, POUR-Monitoring, Entlassungskriterien)
- **Reasoning-Modi**: vigilanz- und mustererkennungsbasiert (Anaphylaxie-Trias, MH-Trias, LAST-Phänomenologie), antizipativ, multimodal-integrativ, regelkreisbasiert, pharmakodynamisch denkend, algorithmisch in Notfällen (ALS, DAS, MHAUS, LAST), closed-loop-kommunikativ (SBAR, Read-back)
- **Berufseigene Bewertungskompetenz**: Verlaufsbeobachtung mit Eskalationsentscheidung; kein gesetzlich verankerter Vorbehaltsaufgabenkatalog
- **International**: UK BSc ODP (Operating Department Practitioner, HCPC, CODP); USA Master CAA (Certified Anesthesiologist Assistant, ARC-AA/CAAHEP) + DNP CRNA; Skandinavien: Pflege-Spezialisierungsmodell; DACH: CH und AT Pflege-Spezialisierung (NDS HF), Deutschland ATA-Direktausbildung als DACH-Sonderweg
- **Reasoning-Frameworks**: ANTS (Aberdeen, Fletcher et al.); Crisis Resource Management nach Gaba/Howard/Fish (Stanford); Situation Awareness nach Endsley (Level 1-3); Cognitive Aids (Stanford Emergency Manual, MHAUS, DAS)
- **Wissenskernsäulen**: Atmungsphysiologie und Beatmung, Hämodynamik (Vorlast, Nachlast, Inotropie), Pharmakologie (Anästhetika, Analgetika, Muskelrelaxanzien, Antagonisten, Vasoaktiva), Atemwegsanatomie, Notfallmedizin (BLS/ALS, Anaphylaxie, MH, LAST)

### DA — Diätassistenz
**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/berufsbild-da.md

- **Leitbild**: therapeutisch tätiger Gesundheitsfachberuf für Ernährungstherapie und Ernährungsprävention; älteste therapeutische Profession dieser Gruppe in Deutschland; Selbstverständnis als Therapeut:in, nicht als Berater:in
- **Gesetzliche Grundlage**: Diätassistentengesetz (DiätAssG) 1994; eigenverantwortliche Ernährungstherapie auf ärztliche Anordnung; G-BA Heilmittel-Richtlinie
- **Reasoning-Modell**: German-Nutrition Care Process (G-NCP), VDD-Manual 2015, seit 2017 verbindlich; 5 Schritte: Ernährungsassessment → Ernährungsdiagnose (PESR-Format: Problem, Ätiologie, Symptome/Zeichen, Ressourcen, förderliche R+ und hemmende R−) → Planung → Durchführung → Evaluation (mit Re-Assessment). Korrigiert in v0.2 (2026-11-30): Bis dahin stand für das R „Reaktion“; dafür fand sich kein Beleg, Hager et al. 2018 und Köpcke 2022 lösen es als Ressourcen auf
- **Ressourcen im PESR-Format**: Eigenschaften, Kräfte, Möglichkeiten und Fähigkeiten der Person oder ihres Umfelds, die die Bewältigung des Ernährungsproblems beeinflussen können. Besonderheit des G-NCP: Die Ernährungsdiagnose des NCP (USA) und des britischen Modells führt keine Ressourcen
- **Wissenstiefe**: Funktionsblock-Sicht als Default („welche Stoffwechselfunktion ist gestört, mit welcher Konsequenz für Substratbedarf und -verträglichkeit“), pathomechanistisch vertieft, wo therapeutische Konsequenzen unmittelbar daran hängen (Beispiel Phenylketonurie)
- **Besonderheit**: berufseigene Ernährungsdiagnose als formalisierte nicht-medizinische Problemformulierung mit Interventionsbezug; längsperspektivische Therapieführung über Wochen bis Monate
- **International**: EFAD-Standards; NCP USA; NDCP UK; akademische Ausbildung als europäischer Standard

### SLT — Sprach-, Sprech-, Stimm- und Schlucktherapie (Logopädie)
**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/berufsbild-slt.md

- **Leitbild**: therapeutisch tätig für Prävention, Diagnostik, Therapie, Beratung und Nachsorge bei Störungen der Sprache, des Sprechens, der Stimme, des Hörens, des Schluckens und der Kommunikation; "Sprache ist Teilhabe" als gesellschaftspolitisches Leitbild
- **Gesetzliche Grundlage**: LogopG 1980; seit 1.1.2025 reguläre Hochschulausbildung möglich; GKV-Heilmittelerbringer nach § 124 SGB V
- **Reasoning-Modell**: Clinical Reasoning-Repertoire nach Beushausen (aufbauend auf Higgs/Jones) mit ICF/ICF-CY als Klassifikationsrahmen; Reasoning-Formen: prozedural, interaktiv, konditional, narrativ, pragmatisch-ethisch, didaktisch; kein einheitliches Prozessmodell wie G-NCP
- **Störungsachsen**: Sprache (Aphasien, Sprachentwicklungsstörungen), Sprechen (Dysarthrien, Sprechapraxien, Stottern), Stimme (Dysphonien, Laryngektomie-Rehabilitation), Schlucken (Dysphagien), Hören (CI-Rehabilitation), Kommunikation (AAC, Autismus)
- **Besonderheit**: biopsychosoziale Orientierung; ICF nicht Reasoning-Prozess selbst, sondern Ordnungsrahmen für Diagnostik und Zielsetzung; längsperspektivische Therapieführung; Angehörigenarbeit als eigene Schnittstelle

---

## Synthesedokument MT-Familie
**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/mt-familie-synthese.md

### Gemeinsame Befunde der MT-Familie
- Alle drei Berufe im MTBG mit gesetzlich verankerter berufseigener Bewertungstätigkeit
- 3-jährige schulische Ausbildung, 4600 Stunden (MTL und MTR: 2600 Unterricht plus 2000 praktische Ausbildung, MTF: 2400 plus 2200, Anlagen 5 und 6 MTAPrV)
- Praxisanleitung im Umfang von mindestens 15 Prozent der praktischen Ausbildungsstunden (§ 19 Abs. 2 Satz 1 MTBG); die Länder können bis zum 31. Dezember 2030 einen geringeren Umfang zulassen, nicht unter 10 Prozent. Praxisanleitende brauchen die Berufserlaubnis, mindestens ein Jahr Berufserfahrung, eine berufspädagogische Zusatzqualifikation von mindestens 300 Stunden und jährlich mindestens 24 Stunden Fortbildung (§ 8 Abs. 1 MTAPrV). In Synthese und Berufsbildern seit 2026-09-16 richtig formuliert
- Akademisierungsrückstand: Deutschland einziges DACH-Land mit schulischer Ausbildung in allen drei Profilen
- Konsistente didaktische Lücke: kein etabliertes berufseigenes Reasoning-Modell in Deutschland (MTL: TTP als Ausnahme)

### Vergleich berufseigener Bewertungstätigkeiten
| Profession | Tätigkeit (gesetzlich) | Ergebnis |
|---|---|---|
| MTF | Vorbefundung (§ 5 Abs. 3 MTBG) | funktioneller Fachbefund |
| MTR | Beurteilung der Qualität der Ergebnisse (§ 5 Abs. 2 MTBG); auf Verordnungsebene Erkennen rücksprachepflichtiger Abweichungen von Normbefunden (Anlage 2 I.1.b MTAPrV) | struktureller Fachbefund |
| MTL | Validierung (§ 5 Abs. 1 MTBG): technische und biomedizinische Validation bis zur Freigabe des Laborberichts (Anlage 1 I.1.j MTAPrV) | kompositorischer Fachbefund |

### Vorschlag MT-übergreifendes 6-Phasen-Modell
1. Auftragsverstehen (klinische Frage, welche Untersuchung ist angefordert, Kontext)
2. Indikations- und Sicherheitsprüfung (passt die Untersuchung zur Fragestellung, Kontraindikationen, Strahlenschutz, Probenqualität)
3. Vorbereitung und Durchführung (protokoll- und qualitätsgerecht, Plausibilitätskontrolle)
4. Berufseigene Bewertungstätigkeit mit Fachbefund als Ergebnis (profession-spezifisch)
5. Übergabe an verantwortlichen Behandler (strukturiert, mit Limitationshinweisen, Critical Values)
6. Reflexion und Konsequenzen (QM, SOP-Anpassung, Weiterbildung)

Phase 1 und der Prüfpunkt der Phase 2 sind für die MTF im Eingangsmodul zur Fragestellung ausgearbeitet (siehe SOFL). Synthese v0.4 (2026-10-25) folgt dabei der Begriffsregel „Verfahren“.

### Internationaler Werkzeugkasten
- **Prozessmodelle**: TTP (Lundberg/Plebani, ISO 15189), Lundvall 3-Phasen-Modell, Sonographic Reasoning Method (Thoirs)
- **Querliegende Reasoning-Sprache**: dual-process theory, cognitive continuum, pattern recognition, hypothetisch-deduktives Vorgehen, plausibility check, technical-pitfall awareness, guideline-grounded reasoning
- **Stufenarchitekturen**: UK MSC (Assistant/Associate, Practitioner BSc, Scientist MSc, Higher Specialist Doctorate), UK 4 Pillars of Practice (Clinical, Leadership, Education, Research), US ASCP-Specialist/ARRT-Postprimary/ASET ND Tech I-III
- **EPA-Konzept** als Kompetenzlogik (ten Cate et al.)
- **Klinische Physiologie Skandinavien** als institutionelles Modell für die Sichtbarmachung der funktionellen Befundkategorie

---

## Berufssozialisation in der MT-Familie (v0.1, 2026-09-17)
**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/berufssozialisation-in-der-mt-familie.md

Bezugsdokument zur beruflichen Sozialisation und Persönlichkeitsbildung von MTF, MTR und MTL (Kompetenzbereich IV der MTAPrV, bei MTR V). Die drei Profile verweisen im Kopf darauf, statt einen eigenen Abschnitt zu führen.

- **Normativer Anker**: Gesetz, Verordnung und Begründung; der Normtext definiert „berufliches Selbstverständnis“ nicht, nennt keine Methoden und verortet die Stunden nicht im Ausbildungsverlauf
- **Gemeinsames Sozialisationsziel**: die Kategorie des eigenen Fachbefunds und kategoriale Reinheit; Verantwortung ohne Diagnosehoheit; Eskalation als geübte Handlung; Qualität und Sicherheit; die Person hinter Probe, Bild und Signal; Fehlerhaltung (etwa das Anchoring an die Verdachtsdiagnose); die Rolle positiv bestimmen statt als Rest zwischen Ärzten und Pflege
- **Hebel**: Sozialisation entsteht vor allem an den Praxisorten, nicht in isolierten Schulstunden; Reflexion wirkt nur angeleitet; Sprachproben und Reflexionsgespräche sind zugleich Lehr- und Prüfformat
- **Nachweis**: qualifizierte Leistungseinschätzungen und Jahresnoten (§§ 6, 7 MTAPrV), mündlicher Prüfungsteil, Reflexionsgespräche des praktischen Teils; Prüfvorschlag einer gemeinsamen Absolventenbefragung der drei Schulen
- Profession-spezifische Ziele und Unterschiede zu den Schwesterberufen je Beruf; Belegmarken [N] Normtext, [B] Begründung, [R] Rahmenlehrplan, [V] eigene Konzeptdokumente, [L] Literatur, [E] Einschätzung

---

## Typologische Achsen der Berufsbilder
**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/typologische-achsen-der-berufsbilder.md

| Achse | DA | SLT | MTF | MTR | MTL | ATA |
|---|---|---|---|---|---|---|
| A. Reasoning-Architektur | G-NCP (5 Schritte + Re-Assessment) | Repertoire (Beushausen) + ICF | Sonographic Reasoning Method (Thoirs); kein dt. Modell | Lundvall 3-Phasen, dual-process, PIE/PCE | TTP (Lundberg/Plebani), ISO 15189 | ANTS, CRM (Gaba), Situation Awareness (Endsley) |
| B. Zeitliche Architektur | Wochen-Monate | Wochen-Monate | punktuell (Kurzverläufe) | doppelt: punktuell in Diagnostik, Wochen in Strahlentherapie | punktuell, probenbezogen | kontinuierlich-vigilant (perioperativ) |
| C. Akteursrolle | therapieführend | therapieführend | durchführend, befundend (Vorbefundung) | durchführend, qualitätsbewertend | durchführend, validierend | überwachend, eskalierend |
| D. Berufseigene Bewertung/Ergebnis | Ernährungsdiagnose (PESR) | sprachther. Diagnostik (ICF) | Vorbefundung → funktioneller Fachbefund | Bildqualitätsbewertung, Erkennen rücksprachepflichtiger Abweichungen → struktureller Fachbefund | tech. und biomed. Validation → kompositorischer Fachbefund | Verlaufsbeobachtung + Eskalation (kein Fachbefund) |
| E. Verhältnis zur ärztl. Diagnose | komplementär | komplementär | vorbereitend + eigenständig | vorbereitend + eigenständig | vorbereitend + analytisch | vorbereitend, begleitend |
| F. Default-Wissenstiefe | Organsystem funktionell | Organ/System funktionell | Organ/Organsystem funktionell | Anatomie+Bildmorphologie+Strahlenphysik | Molekül, Zelle, Stoffwechsel | Physiologie+Pharmakologie (Anästhesie) |
| G. Reasoning-Modus | prozess-, beziehungsorientiert | prozess-, kommunikativ | signal-messwertorientiert; regelkreisbasiert | bild-mustererkennend; anatomisch; strahlenphysikalisch | präanalytisch; analytisch-methodisch; statistisch-qualitätsgesichert | vigilanz-mustererkennend; antizipativ; pharmakodynamisch |
| I. Befundkategorie | Therapieberuf | Therapieberuf | funktionell-dynamisch | strukturell-morphologisch (Hybridfelder) | kompositorisch-stofflich (Hybridfelder) | nicht Teil der Trias; anschlussfähig an funktionell-dynamisch |
| J. Bezugsgröße der Wissensselektion | Prozessmodell G-NCP; Ernährungstherapie im Versorgungskontext | ICF/ICF-CY als Ordnungsgröße; Teilhabe als Zielbezug | funktionsdiagnostischer Prozess (Anlage 3 MTAPrV); Bezugswissenschaften ohne Chemie | Prozess der Bildgebung, der Bestrahlung, der nuklearmedizinischen Therapie (Anlage 2); Anatomie modalitätsgebunden, ohne Mathematik | biomedizinischer Analyseprozess (Anlage 1); ohne Anatomie in der Analytik, mit Biochemie und Chemie; TTP als Prozessmodell | offen (perioperativer Verlauf als Kandidat, zu prüfen) |

### Achse J — Bezugsgröße der Wissensselektion (seit v0.4 vom 2026-09-16 in Abschnitt 2 eingearbeitet, aus dem Nachtrag vom 2026-07-15)
- Leitfrage: Worauf wird das bezugswissenschaftliche Grundlagenwissen zurückgebunden? Nicht „Brauchen die das?", sondern „Brauchen die das wofür?"
- Need-to-know ist keine Eigenschaft eines Inhalts, sondern eine Relation zu einer Bezugsgröße. Die Selektionskraft ist umgekehrt proportional zur Weite der Bezugsgröße: bei „Gesundheitsberuf" als Bezug ist alles rückgebunden und damit nichts
- Belegte Verortung: die MTAPrV setzt die Bezugsgröße im Verordnungstext selbst und schneidet die Bezugswissenschaften je Anlage verschieden zu (biomedizinischer Analyseprozess, Prozess der Bildgebung, funktionsdiagnostischer Prozess). Wäre die Bezugsgröße der Gesundheitsberuf, wären die Listen gleich
- Präzisierung 2026-09-11: „MTL ohne Anatomie" gilt für die Analytik (Anlage 1 I.1), nicht für die Präparatetechnik (Anlage 1 I.2.a nennt anatomisch-pathologisches Wissen als eigenes Wissen)
- Historisch: das DDR-Curriculum der MTF von 1982 benannte die Grundlagenfächer bereits funktional (eigenes Fach „Grundlagen der Funktionsdiagnostik", den Organsystemen vorgelagert). Die Bezugsgrößen-Logik ist damit älter als die MTAPrV
- Stellung im Achsengefüge: I (Befundkategorie) → J (Bezugsgröße) → F (Default-Wissenstiefe). Ein Curriculum, das J unbestimmt lässt, kann F nicht begründen und produziert denselben Grundlagenkanon für MTF, MTR und MTL
- Offen: Verortung von ATA sowie von DA und SLT (dort verbandlich, nicht normativ gesetzt), Verhältnis zu Achse H

---

## MTF — Rechtsrahmen und curriculare Freiheit (v0.6, 2026-09-16)
**Volltext:** https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/mtf-rechtsrahmen-und-curriculare-freiheit.md

Kernbefund (Abschnitt 1 des Dokuments):
- Das geltende Recht (MTBG, MTAPrV) kennt keine Unterrichtsfächer, keine Fachstundenzahlen und keine Fachnoten. Der Fächerkanon der MTA-APrV 1994 ist ersatzlos durch Kompetenzbereiche ersetzt
- Physik, Anatomie, Physiologie und Krankheitslehre existieren nur noch als Bezugswissenschaften in einer einzigen Klausel (Anlage 3 MTAPrV, Kompetenzbereich I lit. a)
- Die Norm fordert die Rückbindung an den funktionsdiagnostischen Prozess, sie leistet sie nicht
- Die Weite der Bezugsgröße entscheidet über die Selektionskraft (Achse J)
- Der Block „Grundlagen plus Fachdiagnostik" ist praktisch unverändert groß. Die Reform hat nicht gekürzt, sondern entgrenzt
- Die Bezugswissenschaften sind in den vier Anlagen berufsspezifisch verschieden geschnitten
- Die MTF stammt nicht aus dem gemeinsamen Stamm von 1921, sondern aus der DDR, deren Curriculum von 1982 die Grundlagenfächer funktional benannte
- Ein bundesweiter MTF-Lehrplan existiert nicht. Baden-Württemberg hat keine Vorgabe (am 2026-09-16 nachgeprüft: einzige Landesnorm mit MTBG-Bezug ist die Zuständigkeitsregelung), Sachsen eine lernfeldstrukturierte Stundentafel
- Weitere Abschnitte: Rechtsquellen und Fundstellen, historische Genese (von einem Beruf zu vier Berufen), Umstellung Fächerkanon zu Kompetenzbereichen, Mapping alt zu neu, Landesebene, Statement zur Curriculumplanung in den Grundlagenfächern, Verankerungslogik je Grundlagenfach, offene Punkte, Quellenlage und Evidenzgrad
- § 7 Abs. 3 MTAPrV seit v0.6 richtig zitiert: „Das Nähere zur Bildung der Jahresnoten regeln die Länder“; die Entwurfsfassung „Einzelnoten der Lernbereiche“ hat der Bundesrat gestrichen (BR-Drs. 635/21 (Beschluss)). Stundenwerte der Anlagen 5 und 6 an der konsolidierten amtlichen Fassung gegengeprüft; „MTL ohne Anatomie“ auf die Bezugswissenschaftsklausel der Analytik präzisiert (die Präparatetechnik verlangt anatomisch-pathologisches Wissen)

---

## Volltexte — Raw-URLs

### Berufsbilder
- MTF: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/berufsbild-mtf.md
- MTR: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/berufsbild-mtr.md
- MTL: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/berufsbild-mtl.md
- ATA: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/berufsbild-ata.md
- DA: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/berufsbild-da.md
- SLT: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/berufsbild-slt.md
- MT-Familie Synthese: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/mt-familie-synthese.md
- Berufssozialisation in der MT-Familie: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/berufssozialisation-in-der-mt-familie.md
- Typologische Achsen (mit Achse J): https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/typologische-achsen-der-berufsbilder.md
- MTF — Rechtsrahmen und curriculare Freiheit: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/mtf-rechtsrahmen-und-curriculare-freiheit.md
- Ausbildungsgang-spezifische Dokumenterstellung: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/ausbildungsgang-spezifische-dokumenterstellung.md
- Template: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/berufsbilder/berufsbild-template.md

### SOFL
- Trias der Befundkategorien: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/sofl/trias-der-befundkategorien.md
- Krankheitsprozess Definition: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/sofl/krankheitsprozess-definition.md
- Systemtheoretische Abgrenzung (funktionell/strukturell/psychogen): https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/sofl/systemtheoretische-abgrenzung.md
- Variablen in physiologischen Systemen: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/sofl/variablen-in-physiologischen-systemen.md
- Unterrichtsstruktur und Methodik der Krankheitslehre: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/sofl/unterrichtsstruktur-und-methodik-der-krankheitslehre.md
- Wissensordnung unter KI: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/sofl/wissensordnung-unter-ki.md
- Fragestellung an die Funktionsdiagnostik – Eingangsmodul zum Prüfprotokoll: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/sofl/fragestellung-an-die-funktionsdiagnostik.md
- Prüfprotokoll zur modellbasierten Plausibilitätskontrolle: nicht gespiegelt (siehe SOFL)

### Diagnostik
- Fundamentale Ansätze der Diagnostik: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/diagnostik/fundamentale-ansaetze-der-diagnostik.md
- Funktionsorientierte Medizin: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/diagnostik/funktionsorientierte-medizin.md

### PiCA-Projektregister
- PiCA-TODO-Register (offene Aufgaben; migriert ins PiCA-Repo): https://raw.githubusercontent.com/mfauler/pica-knowledge-base/main/todos/README.md

### Klinik
- DD posttraumatischer Kopfschmerz, Schwindel, Vertikalnystagmus: https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/klinik/dd-posttraumatischer-kopfschmerz-schwindel-vertikalnystagmus.md

### Todo
- Sonographie in der MTR-Ausbildung — Bedeutung, Kompetenzniveau, Trias-Einordnung (Textbausteine für Berufsbild – MTR und Trias Abschnitt 5; 2026-09-02, am 2026-09-11 in den Vault-Ordner To-Does übernommen, Status offen): https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/todo/sonographie-mtr-ausbildung-kompetenzniveau.md

---

*Generiert von /update-claude-web-context am 2026-05-07, aktualisiert am 2026-09-11 aus der Doc_gen-Session und am 2026-11-30 aus einer SOFL-Session nach demselben Verfahren (Abgleich aller drei Vault-Ordner; zwei neue Volltexte, das Prüfprotokoll bewusst nicht gespiegelt; Korrekturhinweise zu den inzwischen erledigten Requests durch den korrigierten Stand ersetzt)*
