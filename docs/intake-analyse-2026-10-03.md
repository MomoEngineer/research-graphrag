# Intake: Lauf und Fehleranalyse vom 2026-10-03

## Auftrag und Ergebnis

Den bestehenden Intake nach [CONTRIBUTING.md](../CONTRIBUTING.md) ausführen und Probleme
anhand realer Ausführung analysieren. Kein erzwungenes Übernehmen von Titelverdachtsfällen,
keine Bereinigung historischer Daten und keine spekulative Codekorrektur.

**Ein produktiver Lauf, Exit 0, Dauer 1153,62 Sekunden (19 Minuten 14 Sekunden).**
Zuvor ein Trockenlauf mit Exit 0 und SHA-256-Gegenprüfung der gesicherten Live-Dateien:
0 Abweichungen. Der produktive Lauf wurde nicht wiederholt und nicht zurückgesetzt; die
erfolgreich übernommenen Paper bleiben im Korpus. Testwiederholungen benutzten ausschließlich
frische pytest-Temp-Verzeichnisse, nicht den produktiven Bestand.

Ausführung vom Repository-Root mit dem venv-Interpreter, Python 3.13.11:

- `python -m scripts.intake --dry-run`
- `python -m scripts.intake`
- `python -m scripts.status` vor und nach dem produktiven Lauf
- `python -m pytest tests/test_intake.py tests/test_intake_reference.py tests/test_pipeline.py tests/integration/test_phase6_freshness.py -q`
- Isolierte Wiederholung: `python -m pytest tests/test_intake_reference.py::test_a_stub_without_abstract_is_flagged -q`

Dabei steht `python` für den explizit verwendeten venv-Interpreter, nicht für den PATH-Default.
Die importierten Module melden einen Pfad unter `C:\Users\A79006434\Eigene-Daten`;
`Path.samefile()` und SHA-256 bestätigen dieselbe physische Pipeline-Datei wie im J:-Workspace.

## Sicherung und Wiederholbarkeit

Die Ordner [papers](../papers), [data](../data) und [metadata](../metadata) sind Junctions
auf den zweiten, OneDrive-basierten Workspace. Vor dem Lauf wurde außerhalb des Repos gesichert:

- Eingang einschließlich Quarantäne und aller vier PDFs;
- alle Canonicals und der vollständige Indexordner einschließlich vorhandener Alt-Sicherung;
- alle direkt unter dem Datenordner liegenden Dateien, insbesondere Manifest und Protokolle;
- Metadaten und historische Übersicht;
- Inventar des bestehenden Korpus (Namen, Größen, Zeitstempel);
- SHA-256-Inventar der Sicherungsdateien (2568 Dateien vor Erstellung des Prüfinventars).

Lokaler Sicherungsort:
`C:\Users\A79006434\AppData\Local\Temp\research-graphrag-intake-20261003-153044`.
Die echte Lauf-Ausgabe liegt dort zusätzlich in `intake-real.log`.
Dies ist eine temporäre Untersuchungssicherung, kein dauerhaftes Backup.

Das ist **keine vollständige Kopie des bestehenden Korpus**. Für diesen konkreten Lauf ist
die Sicherung ausreichend: Der Trockenlauf plante ausschließlich zwei neue Zieldateien,
keine Löschungen, keine Quarantäne und keinen Stub-Upgrade. Nachher fehlen 0 ursprüngliche
Korpusdateien; 0 ursprüngliche Dateien haben eine geänderte Größe.

Vor einer erneuten produktiven Reproduktion müssten die beiden neuen Korpusdateien entfernt,
der gesamte gesicherte Eingang, Canonical-/Indexbestand, das Manifest und die Protokolle
exakt zurückgespielt werden. Neu entstandene Artefakte müssten dabei ebenfalls entfernt werden;
bloßes Zurückkopieren der PDFs genügt nicht. Vorher den erfolgreichen Endzustand separat sichern
und parallele Schreibzugriffe ausschließen. Der Restore wurde nicht ausgeführt oder erprobt.

## Entscheidungen über die vier PDFs

| PDF-Titel | Entscheidung | Beleg |
| --- | --- | --- |
| Artificial Intelligence - A Modern Approach | Liegen geblieben | Titelähnlichkeit 1,00; verwaistes Canonical, siehe Befund 1 |
| Machine learning - Trends, perspectives, and prospects | Übernommen | Neu; Flags `missing_abstract`, `short_chunks:3` |
| Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks | Liegen geblieben | Titelähnlichkeit 0,87 zu einem NeurIPS-2020-Korpustitel; kein harter Duplikatnachweis |
| The Impact of AI on Developer Productivity - Evidence from GitHub Copilot | Übernommen | Neu; keine gemeldeten Qualitätsflags |

Keine Datei wurde gelöscht oder in die Quarantäne verschoben. Die vier PDFs sind gegenüber
der Sicherung **SHA-256-identisch erhalten**, jeweils im Eingang oder Korpus.
Beide übernommenen Paper sind anhand ihrer hashbasierten `paper_id` im neuen Index bestätigt.
Metadaten, Kurationsdaten, Referenzliste und historische Übersicht sind byte-identisch geblieben.
Das Intake-Protokoll wurde ausschließlich um die vier Entscheidungen ergänzt.

## Messwerte: vorher und nachher

| Größe | Vorher | Nachher |
| --- | ---: | ---: |
| Quelldateien und Manifest-Einträge, einschließlich Referenz-Stubs | 3645 | 3647 |
| Eindeutige Paper-IDs im Manifest | 3591 | 3593 |
| Canonical-Dateien | 2543 | 3594 |
| Manifest-Paper ohne Canonical | 1304 | 0 |
| Canonical ohne Manifest-Referenz | 256 | 1 |
| Paper im Index | 1087 | 3594 |
| Chunks im Index | 78241 | 232357 |
| Communities | 380 | 1239 |
| Zitationskanten | 5376 | 16865 |
| Referenz-Einträge im Index | 24 | 364 |

Der Zuwachs im Index ist **nicht** der Ertrag zweier neuer PDFs: Der vollständige Ingest
hat zusätzlich einen bereits vorher inkonsistenten Bestand nachgezogen. 367 bestehende
Manifest-Einträge wurden aktualisiert (364 Referenz-Stubs, 3 PDFs); 2 kamen hinzu, 0 entfielen.
Die genaue historische Ursache der vorausgehenden Bestandsabweichung ist nicht nachgewiesen.
Alle Canonicals hatten vor und nach dem Lauf Schema `0.5.0`; kein Canonical-Schema-Upgrade.

SQLite `PRAGMA integrity_check` liefert `ok`. Im Indexordner blieb keine temporäre
Indexdatei oder SQLite-Sidecar zurück. Die unterschiedliche Anzahl von Dateien und eindeutigen
Paper-IDs ist nicht allein ein Fehlerbeleg: Die Pipeline verwendet hashbasierte IDs.

## Befund 1: Verwaistes Canonical verhindert Wiederaufnahme

**Belegt und nach dem Lauf weiterhin vorhanden.**

- Paper-ID `ca4fca8dd8892964`, SHA-256
  `ca4fca8dd88929646e06f584ae5ce4d84c8272de0f4c3b8abd55118b80152cfa`.
- Canonical bereits in der Vorher-Sicherung vorhanden und nachher inhaltlich unverändert.
- Seine `source_uri` zeigt auf das Original von „Artificial Intelligence - A Modern Approach“
  im Korpus; dieses Original fehlt. Es gibt keine zugehörige Manifest-Referenz.
- Das identische PDF liegt tatsächlich im Eingang, wird aber wegen `title_suspicion` behalten.
- Der neue Index enthält diese Paper-ID trotzdem.

Die Ursache liegt im Zusammenspiel von [load_corpus()](../src/research_graphrag/intake.py):
Es lädt alle Canonicals, auch verwaiste, und berücksichtigt deren Titel. Der SHA-256-Pfad
liest dagegen das Manifest und verlangt eine wirklich vorhandene Korpusdatei. Damit verhindert
der verwaiste Titel die Wiederherstellung der fehlenden Quelle.
[ingest()](../src/research_graphrag/pipeline.py) baut anschließend den Index aus **allen**
Canonical-Dateien; die Waise bleibt sichtbar, obwohl der Originalpfad nicht auflösbar ist.

Empfohlener Folgefix: Korpus-Prüfgrundlage und Index-Eingangsmenge auf tatsächlich gültige
Quellen/Manifest-Zuordnungen abstimmen; den Wiederaufnahmefall als Regressionstest abdecken.
Keine pauschale Canonical-Löschung: Vorher klären, ob Quellen nur vorübergehend fehlen.
Für dieses konkrete Paper ist eine gezielte Wiederherstellung des Originals möglich, weil
der identische Hash nachgewiesen ist. Sie wurde nicht außerhalb des Intake erzwungen.

## Befund 2: Windows-Indexaustausch scheiterte einmal in den Tests

Der erste gezielte Testlauf ergab **53 bestanden, 1 fehlgeschlagen**.
`test_a_stub_without_abstract_is_flagged` scheiterte bei `os.replace()` in
[_build_index_atomically()](../src/research_graphrag/pipeline.py) mit
`PermissionError: [WinError 5] Zugriff verweigert` beim Austausch des Testindex.

Danach:

- derselbe Test isoliert mit neuer Fixture: **1 bestanden**;
- dieselbe Suite erneut mit neuen Fixtures: **54 bestanden**.

Der produktive Lauf hatte diesen Fehler **nicht**. Die einmalige Verweigerung ist belegt,
aber nicht zuverlässig reproduziert. Eine konkrete Ursache (Scanner, fremder Handle,
anderer Sperrer) wurde nicht identifiziert. Die Index-Builder schließen ihre eigenen
SQLite-Verbindungen explizit; ein nachgewiesenes Connection-Leak liegt nicht vor.
Der Testpfad liegt im lokalen Temp-Verzeichnis, daher ist dies kein Beleg gegen OneDrive.

Kein spekulativer Retry oder breit gefasstes Exception-Swallowing eingebaut. Bei erneutem
Auftreten den sperrenden Prozess/Handle erfassen und einen gezielten Fehlerfalltest ergänzen.

## Weitere Betriebsbefunde und Grenzen

- **Parserwarnungen:** `incorrect startxref pointer`, doppelte `/ToUnicode`-/`/Group`-Schlüssel
  und falsche Objektverweise wurden gemeldet. Der Lauf endete trotzdem mit Exit 0.
  Die Ausgabe ordnet die Warnungen nicht eindeutig einzelnen PDFs zu; kein unbelegter
  Zusammenhang mit den vier Eingangspapern. Erfolgreiche Extraktion beweist nicht, dass
  jede Passage inhaltlich korrekt extrahiert wurde.
- **Gesamt-Intake nicht atomar:** Verschiebungen und Log erfolgen vor dem Indexbau;
  Canonicals und Manifest können bereits geändert sein, wenn der spätere Indexaustausch
  scheitert. Nur der Austausch der vollständig gebauten SQLite-Datei ist atomar.
- **Status-Exitcode:** Trotz angezeigter Inkonsistenzen liefert das Statusskript Exit 0.
  Bei Automatisierung die Befunde bzw. `StatusReport.consistent` prüfen, nicht nur den Exitcode.
- **Ausgabe-Encoding:** Die erste PowerShell-Pipeline zeigte Mojibake bei Umlauten;
  Protokolldatei und Quelldateien enthalten korrektes UTF-8. Nach Setzen der Konsolen-Ausgabe
  auf UTF-8 war der Status korrekt lesbar. Kein damit belegter Daten- oder Quellcodefehler.
- **Dokumentationsdrift:** CLI-Docstring und Übersicht-Hilfetext behaupten noch neue
  Entwurfszeilen, obwohl der aktuelle Intake seit G4 keine neuen Zeilen mehr erzeugt.
- **Validierungsumfang:** Gezielte bestehende Regressionstests und Datenprüfungen, keine
  vollständige DoD- oder Retrieval-Evaluation. Keine Gold-Sets/Baselines neu eingefroren.

## Verbleibender Handlungsbedarf

1. Wiederaufnahme gegen verwaiste Canonicals absichern und den konkreten Originalpfad herstellen.
2. Bei erneutem Windows-Swap-Fehler den tatsächlichen Sperrer messen, nicht vermuten.
3. CLI-Hilfetexte und gegebenenfalls automatisierbare Konsistenzprüfung nachziehen.

Bestehende lokale Änderungen an MCP-Konfiguration, Server-README und VS-Code-Einstellungen
wurden nicht verändert. An produktivem Python-Code wurden in dieser Untersuchung keine
Änderungen vorgenommen.