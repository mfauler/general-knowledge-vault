# general-knowledge-vault

Spiegel zentraler Konzeptdokumente aus dem Obsidian-Vault von Michael Fauler.
Zweck: Bereitstellung als Kontext für Claude.ai (Web/Android) via `web_fetch`.

**Letzte Aktualisierung:** 2026-09-11 (Erstfassungen entfernt, vollständiger Abgleich der Vault-Ordner `Berufsbilder/`, `SOFL/` und `DA/Diagnostik/`, drei neue Volltexte, `_KONTEXT.md` mit Statushinweis)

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
  berufsbild-mtf.md                 MTF – Medizinische Technologie Funktionsdiagnostik (v0.4)
  berufsbild-mtr.md                 MTR – Medizinische Technologie Radiologie (v0.2)
  berufsbild-mtl.md                 MTL – Medizinische Technologie Laboratoriumsanalytik (v0.2)
  berufsbild-ata.md                 ATA – Anästhesietechnische Assistenz (v0.2)
  berufsbild-da.md                  DA – Diätassistenz (v0.1)
  berufsbild-slt.md                 SLT – Sprachtherapie/Logopädie (v0.1)
  mt-familie-synthese.md            Synthese der drei MT-Profile (v0.2)
  typologische-achsen-der-berufsbilder.md  Methodisches Bezugsdokument (v0.3, mit Nachtrag v0.4 Achse J)
  mtf-rechtsrahmen-und-curriculare-freiheit.md  MTF: Rechtsrahmen der Ausbildung und curriculare Freiheit (v0.5)
  ausbildungsgang-spezifische-dokumenterstellung.md
  berufsbild-template.md            Template für neue Berufsbilder

sofl/
  trias-der-befundkategorien.md     Zentrale These: strukturell / kompositorisch / funktionell (v0.2)
  krankheitsprozess-definition.md   Definition Krankheitsprozess für SOFL und PiCA (Fassung 2026-05-14)
  systemtheoretische-abgrenzung.md  Abgrenzung funktionell / strukturell / psychogen
  variablen-in-physiologischen-systemen.md
  unterrichtsstruktur-und-methodik-der-krankheitslehre.md  Grundprinzipien P1 bis P8, Sieben-Schritt-Sequenz (Entwurf 2026-07-09)
  wissensordnung-unter-ki.md        Need-to-know, Nice-to-know, Taxonomieverlagerung (Entwurf 2026-07-09)

diagnostik/
  fundamentale-ansaetze-der-diagnostik.md   Mustererkennung vs. Modellidentifikation
  funktionsorientierte-medizin.md           Störungsbild- vs. Krankheitsbild-orientierter Ansatz

klinik/
  dd-posttraumatischer-kopfschmerz-schwindel-vertikalnystagmus.md   Klinische DD-Diskussion (2026-06)

todo/
  sonographie-mtr-ausbildung-kompetenzniveau.md   Todo: Sonographie in der MTR-Ausbildung (Trias, EPA, Delegationsrahmen), offen (2026-09-02, am 2026-09-11 in den Vault übernommen)
```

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

Synchronisierung über Slash-Command `/update-claude-web-context` in Claude Code (Obsidian-Vault-Sitzung). Der Abgleich vom 2026-09-11 wurde nach demselben Verfahren aus einer Doc_gen-Sitzung vorgenommen (Vault-Volltexte ohne Wikilinks, Slug-Dateinamen, `_KONTEXT.md` und README aktualisiert).
