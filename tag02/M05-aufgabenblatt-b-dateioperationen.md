# M05 – Aufgabenblatt B: Kopieren, Verschieben und Verknüpfen

## Ausgangssituation

Ihre Kursablage aus Aufgabenblatt A ist fertig. Sie benötigen nun eine **zusätzliche Kopie** eines Informationstextes, einen Unterordner für einen Entwurf und einen **Desktop-Verweis** auf einen häufig verwendeten Tipptext.

**Benötigt:** Windows 11, Explorer und Ihre eigene Kursablage im persönlichen Ordner `Dokumente/Grundlagen-EDV`. Arbeiten Sie **nur** mit Ihren Übungsdateien. Wenn das Sollbild aus Aufgabe A noch nicht stimmt, korrigieren Sie es zuerst.

## 1. Kopieren und nur die Kopie umbenennen

1. Öffnen Sie `Dokumente/Grundlagen-EDV/01_IT-Grundlagen`.
2. Markieren Sie **PC-Komponenten.txt** und **kopieren** Sie die Datei mit **Strg + C**.
3. Öffnen Sie `Dokumente/Grundlagen-EDV/02_PowerPoint` und fügen Sie die Kopie mit **Strg + V** ein.
4. Benennen Sie **nur die Datei im PowerPoint-Ordner** in **Fakten-fuer-Folien.txt** um; die Erweiterung `.txt` bleibt erhalten.
5. Prüfen Sie: Im IT-Ordner liegt weiterhin **PC-Komponenten.txt**. Im PowerPoint-Ordner liegt **Fakten-fuer-Folien.txt**. Öffnen Sie beide und vergleichen Sie den Textinhalt.

## 2. Verschieben und am neuen Ort umbenennen

1. Öffnen Sie `Dokumente/Grundlagen-EDV/03_Word`.
2. Erstellen Sie darin den Unterordner **Entwuerfe**.
3. Markieren Sie **Briefentwurf.txt** im Ordner `03_Word` und **verschieben** Sie sie mit **Strg + X**, danach **Strg + V**, nach `03_Word/Entwuerfe`.
4. Benennen Sie die verschobene Datei dort in **Briefentwurf-1.txt** um.
5. Prüfen Sie: In `03_Word/Entwuerfe` liegt **Briefentwurf-1.txt**; unmittelbar in `03_Word` liegt **keine** `Briefentwurf.txt` mehr.

## 3. Eine Verknüpfung auf dem Desktop erstellen

1. Suchen Sie die vorhandene **Windows-Tipps.txt** im Ordner `Dokumente/Grundlagen-EDV/01_IT-Grundlagen`.
2. Klicken Sie die **Datei** mit der rechten Maustaste an. Je nach Windows-11-Anzeige: **Weitere Optionen anzeigen → Senden an → Desktop (Verknüpfung erstellen)**. Der Dozent hilft, falls die Menüfolge abweicht.
3. Wechseln Sie zum persönlichen Desktop. Dort muss jetzt eine **Verknüpfung** zu **Windows-Tipps.txt** vorhanden sein (der automatisch vergebene Linkname kann variieren).
4. Doppelklicken Sie auf die Desktop-Verknüpfung. Es muss der Text aus **Windows-Tipps.txt** geöffnet werden.
5. Öffnen Sie über einen Rechtsklick auf die **Verknüpfung** deren **Eigenschaften → Verknüpfung → Ziel**. Prüfen Sie, dass dieses Ziel die Datei im Kursordner `01_IT-Grundlagen` bezeichnet.
6. Öffnen Sie im Explorer `01_IT-Grundlagen` und prüfen Sie: **Windows-Tipps.txt liegt weiterhin dort.**

## Sollbild B

```text
Dokumente/
└── Grundlagen-EDV/
    ├── 01_IT-Grundlagen/
    │   ├── PC-Komponenten.txt
    │   └── Windows-Tipps.txt
    ├── 02_PowerPoint/
    │   ├── Folienideen.txt
    │   └── Fakten-fuer-Folien.txt
    ├── 03_Word/
    │   └── Entwuerfe/
    │       └── Briefentwurf-1.txt
    └── 04_Excel/
        └── Tabellendaten.txt

Desktop/
└── Verknuepfung auf Windows-Tipps.txt (Name kann abweichen)
```

**Hinweis:** Die Desktop-Verknüpfung ist keine zweite TXT-Datei und befindet sich **außerhalb** des Ordners `Grundlagen-EDV`.

## Selbstkontrolle und kurze Erklärung

- [ ] Original **PC-Komponenten.txt** und Kopie **Fakten-fuer-Folien.txt** existieren an zwei Orten.
- [ ] Die Inhalte beider Dateien stimmen überein.
- [ ] **Briefentwurf-1.txt** liegt nur im Unterordner `03_Word/Entwuerfe`.
- [ ] Die Desktop-Verknüpfung öffnet **Windows-Tipps.txt**; ihr Ziel zeigt in `01_IT-Grundlagen`.
- [ ] Das Original **Windows-Tipps.txt** ist unverändert erhalten.

**Erklären Sie einem Partner oder dem Dozenten:** Was ist der Unterschied zwischen einer Kopie, einer verschobenen Datei und einer Verknüpfung?

## Nur wenn Sie früher fertig sind – optionale Vertiefung

Wenn auf dem Desktop noch `Meine-ersten-Schritte.txt` aus Tag 1 vorhanden ist, **kopieren** Sie diese zusätzlich nach `01_IT-Grundlagen` und vergleichen Sie die beiden Speicherorte. Wenn sie fehlt, demonstrieren Sie einen zweiten Kopierweg an `Tabellendaten.txt`, ohne die Originaldatei zu verschieben. **Optionale Dateien gehören nicht zum verbindlichen Sollbild.**

**Bei Schwierigkeiten:** Verwenden Sie die Hilfekarten M07. Nach jedem Vorgang **Quelle und Ziel** überprüfen. Ändern Sie beim Umbenennen nicht `.txt`.
