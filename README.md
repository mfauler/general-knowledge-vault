# general-knowledge-vault

Spiegel zentraler Konzeptdokumente aus dem Obsidian-Vault von Michael Fauler.
Zweck: Bereitstellung als Kontext für Claude.ai (Web/Android) via `web_fetch`.

**Letzte Aktualisierung:** 2026-11-30 (vollständiger Abgleich der Vault-Ordner `Berufsbilder/`, `SOFL/` und `DA/Diagnostik/`; neu: Berufssozialisation in der MT-Familie, Eingangsmodul zur Fragestellung; Korrekturen aus den Requests seit 2026-09-11 eingearbeitet; das Prüfprotokoll zur Plausibilitätskontrolle ist bewusst nicht gespiegelt)

**Status der Inhalte:** Alle Dokumente sind eigene Entwicklungsarbeiten des Autors und geben seine Sicht wieder. Sie sind an seiner Institution nicht eingeführt oder beschlossen.

---

## Einstiegspunkt

Die konsolidierte Kontextdatei für Claude.ai:

```
https://raw.githubusercontent.com/mfauler/general-knowledge-vault/main/_KONTEXT.md
```

---

## Struktur

```
_KONTEXT.md                         Konsolidierter Index (Persona, Begriffe, Konzepte, Verweise)
README.md                           Diese Datei

berufsbilder/
  berufsbild-mtf.md                 MTF – Medizinische Technologie Funktionsdiagnostik (v0.5)
  berufsbild-mtr.md                 MTR – Medizinische Technologie Radiologie (v0.3)
  berufsbild-mtl.md                 MTL – Medizinische Technologie Laboratoriumsanalytik (v0.3)
  berufsbild-ata.md                 ATA – Anästhesietechnische Assistenz (v0.2)
  berufsbild-da.md                  DA – Diätassistenz (v0.2)
  berufsbild-slt.md                 SLT – Sprachtherapie/Logopädie (v0.1)
  mt-familie-synthese.md            Synthese der drei MT-Profile (v0.4)
  berufssozialisation-in-der-mt-familie.md  Berufliche Sozialisation und Persönlichkeitsbildung in MTF, MTR, MTL (v0.1)
  typologische-achsen-der-berufsbilder.md  Methodisches Bezugsdokument (v0.4, Achse J eingearbeitet)
  mtf-rechtsrahmen-und-curriculare-freiheit.md  MTF: Rechtsrahmen der Ausbildung und curriculare Freiheit (v0.6)
  ausbildungsgang-spezifische-dokumenterstellung.md
  berufsbild-template.md            Template für neue Berufsbilder (v0.2)

sofl/
  trias-der-befundkategorien.md     Zentrale These: strukturell / kompositorisch / funktionell (v0.2)
  krankheitsprozess-definition.md   Definition Krankheitsprozess für SOFL und PiCA (Fassung 2026-05-14, ergänzt 2026-10-25 und 2026-11-30)
  systemtheoretische-abgrenzung.md  Abgrenzung funktionell / strukturell / psychogen (ergänzt 2026-10-25)
  variablen-in-physiologischen-systemen.md
  unterrichtsstruktur-und-methodik-der-krankheitslehre.md  Grundprinzipien P1 bis P8, Sieben-Schritt-Sequenz (Entwurf 2026-07-09, MTL seit 2026-09-17)
  wissensordnung-unter-ki.md        Need-to-know, Nice-to-know, Taxonomieverlagerung (Entwurf 2026-07-09, MTL seit 2026-09-17)
  fragestellung-an-die-funktionsdiagnostik.md  Eingangsmodul zum Prüfprotokoll der MTF: zwei Ebenen der Fragestellung (v0.3)

diagnostik/
  fundamentale-ansaetze-der-diagnostik.md   Mustererkennung vs. Modellidentifikation
  funktionsorientierte-medizin.md           Störungsbild- vs. Krankheitsbild-orientierter Ansatz

klinik/
  dd-posttraumatischer-kopfschmerz-schwindel-vertikalnystagmus.md   Klinische DD-Diskussion (2026-06)

todo/
  sonographie-mtr-ausbildung-kompetenzniveau.md   Todo: Sonographie in der MTR-Ausbildung (Trias, EPA, Delegationsrahmen), offen (2026-09-02, am 2026-09-11 in den Vault übernommen)
```

Das Prüfprotokoll zur modellbasierten Plausibilitätskontrolle in der MTF-Funktionsdiagnostik (SOFL, v0.9) ist bewusst nicht gespiegelt, weil es aus einem Ausbildungsfall abgeleitet ist und Fallmaterial wiedergibt. `_KONTEXT.md` beschreibt es nach seiner Gliederung.

Die gekürzten Erstfassungen vom 2026-05-07 mit Gedankenstrich im Namen (zum Beispiel `berufsbilder/Berufsbild – MTF.md`) wurden am 2026-09-11 gelöscht. Maßgeblich sind die Slug-Dateien, auf die `_KONTEXT.md` verweist. Die alten Fassungen bleiben in der Git-Historie erhalten.

---

## Kerninhalte

- **Trias der Befundkategorien**: strukturell-morphologisch (MTR) · kompositorisch-stofflich (MTL) · funktionell-dynamisch (MTF); ärztliche Diagnose als Synthese; institutionelle Verankerung via Klinische Physiologie Skandinavien
- **SOFL**: Störungsbildorientierte Funktionslehre als didaktische Operationalisierung der funktionellen Befundkategorie; Krankheitsprozess-Klassen 1-4; Kaskaden und PPMs als Bausteine; Unterrichtsstruktur (Modell vor Katalog, Sieben-Schritt-Sequenz) und Wissensordnung (need-to-know über Referenzmodell und Sicherheitskern)
- **Funktionsorientierte Medizin**: störungsbildorientiert (patientendatenbasiert) vs. krankheitsbildorientiert (populationsdatenbasiert); Modellidentifikation vs. Mustererkennung
- **Berufsbilder**: MTF, MTR, MTL (MT-Familie nach MTBG), ATA (ATA-OTA-G), DA (DiätAssG), SLT (LogopG); Reasoning-Modelle, Befundkategorien, gesetzliche Grundlagen, internationale Einordnung
- **Achse J und Rechtsrahmen**: Bezugsgröße der Wissensselektion („Brauchen die das wofür?"), Kompetenzbereiche statt Fächer, Bezugswissenschaften je Anlage der MTAPrV verschieden geschnitten

---

## Synchronisierung

Synchronisierung über Slash-Command `/update-claude-web-context` in Claude Code (Obsidian-Vault-Sitzung). Der Abgleich vom 2026-09-11 wurde nach demselben Verfahren aus einer Doc_gen-Sitzung vorgenommen (Vault-Volltexte ohne Wikilinks, Slug-Dateinamen, `_KONTEXT.md` und README aktualisiert). Der Abgleich vom 2026-11-30 erfolgte nach demselben Verfahren aus einer Sitzung im Projekt SOFL; die Umwandlung ist daran geprüft, dass alle sieben seit 2026-09-11 unveränderten Volltexte byte-gleich herauskamen.
