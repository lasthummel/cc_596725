# Anleitung für Fortgeschrittene: Kurs-Repository mit VS Code nutzen (mit Administratorrechten)

**Freiwillige Zusatzaufgabe – nur bei verbleibender Zeit**  
**Arbeitsumgebung:** Windows 11 (deutsch), persönliches Benutzerkonto mit verfügbaren Administratorrechten für die Installation, Internetzugang  
**Ziel:** Du kannst die vom Dozenten bereitgestellten Kursdateien aus einem GitHub-Repository lokal öffnen und später aktualisieren. Die Aufgabe gehört **nicht** zu den verbindlichen Lernzielen.

> **Wichtig:** Verwende ausschließlich die vom Dozenten mitgeteilte **URL des Kurs-Repositories**. Sie ist nicht zwingend identisch mit der URL des Repositories, in dem die Unterrichtsplanung erstellt wird. Lade Programme nur von den unten verlinkten offiziellen Seiten herunter. Falls Schulungs-PCs Downloads oder die Ausführung von Programmen sperren, versuche nicht, die Sperren zu umgehen; frage den Dozenten.

## 1. Visual Studio Code (VS Code) herunterladen und mit Administratorrechten installieren

**Was ist VS Code?** Visual Studio Code ist ein Editor, mit dem sich unter anderem Markdown-Dateien bearbeiten und in einer formatierten Vorschau anzeigen lassen.

1. Öffne einen Browser und rufe die offizielle Seite [https://code.visualstudio.com/download](https://code.visualstudio.com/download) auf.
2. Suche unter **Windows** nach **System Installer**. Wähle die passende Architektur, bei üblichen Windows-11-PCs meist **x64**.
3. Lade die Datei mit der Endung `.exe` herunter und öffne sie im Ordner **Downloads**.
4. Bestätige die Abfrage der Windows-Benutzerkontensteuerung (UAC), sofern sie zum heruntergeladenen Installer gehört. Verwende bei Bedarf ein dafür berechtigtes Administratorkonto.
5. Akzeptiere die Lizenzbedingungen und folge dem Installationsassistenten. Behalte den vorgeschlagenen Installationsort bei (bei x64 üblicherweise `C:\Program Files\Microsoft VS Code`). Der System Installer stellt VS Code allen Benutzern des Rechners zur Verfügung. Lass die Option zum Hinzufügen zu PATH aktiviert, sofern sie angeboten wird.
6. Schließe den Installer ab und starte VS Code über das Windows-Startmenü **ohne erhöhte Rechte**. Die Sprache der Oberfläche kann Englisch sein; Menübezeichnungen in dieser Anleitung nennen bei Bedarf beide Varianten.

**Kontrolle:** VS Code lässt sich im eigenen Benutzerkonto öffnen.

**Hinweis:** Administratorrechte sind für die systemweite Installation und gegebenenfalls für Updates erforderlich, nicht für die normale Arbeit mit VS Code. Für eine Installation ausschließlich im eigenen Benutzerkonto ist alternativ der User Installer geeignet (siehe M08).

## 2. Git für Windows mit Administratorrechten installieren

**Was ist Git?** Git verwaltet unterschiedliche Versionen von Dateien. VS Code bietet eine Git-Bedienoberfläche, benötigt für die hier gezeigten Git-Befehle aber eine erreichbare Git-Installation.

1. Öffne [https://git-scm.com/install/windows](https://git-scm.com/install/windows).
2. Wähle unter **Standalone Installer** den zur Architektur deines PCs passenden Installer (meist x64), nicht die Portable-Ausgabe.
3. Lade die Installationsdatei herunter und öffne sie. Bestätige die zum Installer gehörende UAC-Abfrage, falls sie erscheint.
4. Folge dem Installationsassistenten. Behalte den vorgeschlagenen Installationsort (üblicherweise `C:\Program Files\Git`) und die Standardoptionen bei, soweit im Folgenden nichts anderes angegeben ist.
5. Falls die Auswahl **Choosing the default editor used by Git** erscheint, kannst du Visual Studio Code als Standardeditor auswählen. Für diese Leseübung ist die Wahl nicht entscheidend.
6. Bei der Auswahl zur PATH-Umgebungsvariablen (**Adjusting your PATH environment**) wähle **Git from the command line and also from 3rd-party software**, sofern angeboten. Dadurch kann auch VS Code Git über PATH finden. Die Variante, die zusätzliche Unix-Werkzeuge systemweit über PATH verfügbar macht, ist für diese Übung nicht erforderlich.
7. Behalte die übrigen Standardoptionen bei, insbesondere den angebotenen Git Credential Manager, und schließe die Installation ab.
8. Schließe alle geöffneten VS-Code-Fenster und starte VS Code erneut, damit die aktualisierte PATH-Umgebungsvariable übernommen wird. Öffne **Terminal → Neues Terminal** (*Terminal → New Terminal*) und gib ein:

   ```powershell
   git --version
   ```

   Es sollte eine Git-Versionsnummer erscheinen. Falls der Befehl nicht gefunden wird, prüfe die Installation und die PATH-Auswahl. Falls eine ältere benutzerspezifische Einstellung `git.path` auf eine nicht mehr vorhandene Portable-Installation verweist, korrigiere oder entferne diese Einstellung.

**Kontrolle:** Git ist installiert, der Versionsbefehl funktioniert und VS Code erkennt Git (beispielsweise ist die Funktion **Git: Clone** in der Befehlspalette verfügbar).

**Wichtig:** Für das Klonen, Lesen und Aktualisieren des Kurs-Repositories benötigst du keine erhöhten Rechte. Verwende dafür dein normales Benutzerkonto und einen Ordner mit eigenen Schreibrechten.

## 3. Ein bekanntes GitHub-Repository in VS Code klonen

**Was bedeutet „klonen“?** Klonen bedeutet, eine lokale Kopie eines Git-Repositories einschließlich seiner Git-Versionsverwaltung anzulegen. Das ist mehr als das Herunterladen einer einzelnen Datei.

**Vorbereitung:** Halte die **HTTPS-URL** des Kurs-Repositories bereit: `https://github.com/lasthummel/cc_596725.git`.


1. Starte VS Code.
2. Öffne die **Befehlspalette** mit **Strg + Umschalt + P**.
3. Gib `Git: Clone` ein und wähle **Git: Clone** (*Git: Klonen*, je nach Oberflächensprache). Alternativ wähle in **Quellcodeverwaltung** (*Source Control*) die Funktion **Clone Repository**.
4. Füge die vom Dozenten erhaltene HTTPS-URL ein und bestätige mit **Eingabe**.
5. Wähle als Speicherort einen Ordner, auf den du Schreibrechte hast, zum Beispiel `Dokumente\Kurs-Repositories`. VS Code legt darin normalerweise einen Unterordner für das geklonte Repository an.
6. Warte, bis das Klonen beendet ist. Bestätige **Open** / **Öffnen**, um den geklonten Ordner in VS Code zu öffnen.
7. Erscheint eine Sicherheitsabfrage zu **Workspace Trust** (Vertrauenswürdigkeit des Arbeitsbereichs), bestätige das Vertrauen nur, wenn du die Quelle kennst und ihr vertraust.

**Zugriffshinweis:** Ein öffentliches Repository kann normalerweise ohne GitHub-Anmeldung geklont werden. Bei einem privaten Repository kann eine Authentifizierung im Browser erforderlich sein; du benötigst dafür eine entsprechende Berechtigung. Gib deine Zugangsdaten nicht an andere weiter.

**Kontrolle:** Links im VS-Code-Explorer siehst du die Ordner und Dateien des Kurs-Repositories. Du hast jetzt eine **lokale Kopie**, die sich nicht automatisch bei jeder Änderung auf GitHub aktualisiert.

## 4. Markdown-Dateien öffnen: Quelltext und Vorschau

**Was ist Markdown?** Eine Datei mit der Endung `.md` enthält Text mit einfachen Formatierungszeichen, etwa `#` für eine Überschrift. VS Code kann den Quelltext oder eine formatierte Vorschau anzeigen.

1. Klicke in VS Code links auf **Explorer** (Dateisymbol; alternativ **Strg + Umschalt + E**).
2. Öffne beispielsweise den Ordner `tag01`, sofern er im Kurs-Repository vorhanden ist.
3. Klicke auf eine Datei mit der Endung `.md`. Der **Quelltext** öffnet sich im Editor.
4. Drücke **Strg + Umschalt + V**, um die **Markdown-Vorschau** zu öffnen. Alternativ: Befehlspalette → **Markdown: Open Preview**.
5. Für **Quelltext und Vorschau nebeneinander**: Aktiviere den Quelltext-Editor und drücke nacheinander **Strg + K**, danach **V** (nicht alle Tasten gleichzeitig). Alternativ: **Markdown: Open Preview to the Side**.
6. Um wieder den **Quelltext** zu sehen, klicke auf den Reiter der `.md`-Datei. Wenn die Vorschau den Platz dieses Reiters eingenommen hat, schließe die Vorschau und öffne die Datei erneut über den Explorer.

**Kontrolle:** Du kannst dieselbe Markdown-Datei im Quelltext und als formatierte Vorschau lesen. Für die Vorschau ist bei VS Code normalerweise keine zusätzliche Erweiterung erforderlich.

## 5. Neue Dateien und Änderungen vom Dozenten holen: Pull

**Was bedeutet „pullen“?** Mit **Pull** holt Git Änderungen aus dem entfernten Repository (GitHub) und versucht, sie mit dem aktuellen lokalen Branch zusammenzuführen. Es werden nicht nur einzelne geöffnete Dateien aktualisiert.

1. Stelle eine Internetverbindung her und öffne in VS Code den **geklonten Repository-Ordner**.
2. Klicke links auf **Quellcodeverwaltung** (*Source Control*; **Strg + Umschalt + G**).
3. Öffne das Menü **…** (Weitere Aktionen).
4. Wähle **Pull** (je nach Version im Untermenü **Pull, Push**). Alternativ öffne die Befehlspalette mit **Strg + Umschalt + P** und wähle **Git: Pull**.
5. Warte auf die Rückmeldung. Öffne danach im Explorer eine Datei, die der Dozent geändert oder neu bereitgestellt hat.

**Kontrolle:** Neue oder aktualisierte Kursdateien sind lokal sichtbar, sofern der Dozent sie bereits ins entfernte Repository übertragen hat und der Pull erfolgreich war.

**Wichtig:** Ein Pull ist **nicht** dasselbe wie **Push** (eigene Commits hochladen) oder **Sync Changes** (kann zusätzlich einen Push ausführen). Für diese Lese-/Übungsaufgabe benötigst du normalerweise **nur Pull**. Ein Pull kann bei lokalen Änderungen zu einem Konflikt führen; bei einer Fehlermeldung nicht mehrfach wahllos klicken.

## 6. Bei Konflikten: lokale Kopie entfernen und erneut klonen

Wenn du das Repository **nur zum Lesen** nutzt und beim Pull ein Konflikt oder ein für dich nicht lösbares Problem entsteht, kannst du als **vereinfachten Notweg für diese Übung** die lokale Kopie löschen und das Repository nochmals wie in Abschnitt 3 klonen.

**Vorher unbedingt prüfen:**
- In dem Repository-Ordner können **eigene lokal erstellte Dateien** liegen, die nie nach GitHub übertragen wurden. **Sie gehen beim Löschen des Ordners verloren**, wenn du sie nicht vorher an einen anderen Ort sicherst.
- Auch eigene Änderungen an vorhandenen Dateien und noch nicht hochgeladene Git-Commits können dadurch verloren gehen.
- Wenn du eigene Arbeit behalten möchtest, sichere sie vorab **außerhalb** des Repository-Ordners, z. B. in einem eigenen Ordner unter `Dokumente`, und kontrolliere die Sicherung.

**Nur wenn die Sicherung erfolgt ist und du die lokale Kopie wirklich nicht mehr brauchst:**

1. Schließe den Repository-Ordner in VS Code (**Datei → Ordner schließen**).
2. Öffne den Windows-Datei-Explorer und navigiere **zum Speicherort des geklonten Repositories**.
3. Lösche **nur den eindeutig identifizierten lokalen Repository-Ordner**, nicht den übergeordneten Ordner mit deinen anderen Dateien.
4. Wiederhole die Schritte aus **Abschnitt 3** mit derselben GitHub-URL.

**Praxis-Hinweis:** In der professionellen Arbeit werden Git-Konflikte normalerweise **mit den Git-Funktionen analysiert und gelöst**, damit eigene Änderungen erhalten bleiben. Das Löschen und erneute Klonen ist nur eine einfache Ausweichlösung für eine lokale **Lesekopie** in dieser freiwilligen Übung – keine allgemeine Empfehlung zur Konfliktbehandlung.

## Selbstkontrolle

- [ ] VS Code wurde systemweit installiert und startet ohne erhöhte Rechte.
- [ ] Git wurde installiert, `git --version` funktioniert und VS Code erkennt Git.
- [ ] Das richtige Kurs-Repository wurde über seine GitHub-URL geklont.
- [ ] Eine `.md`-Datei lässt sich als Quelltext und als Vorschau anzeigen.
- [ ] Du weißt, wie du über **Git: Pull** Änderungen des Dozenten abholst.
- [ ] Du weißt, dass du **eigene Dateien vor dem Löschen eines Repository-Ordners sichern musst**.

## Offizielle Hilfe und weiterführende Informationen

- [VS Code für Windows installieren](https://code.visualstudio.com/docs/setup/windows)
- [Git für Windows herunterladen](https://git-scm.com/install/windows)
- [VS Code: Repositories klonen und Pull verwenden](https://code.visualstudio.com/docs/sourcecontrol/repos-remotes)
- [VS Code: Markdown und Vorschau](https://code.visualstudio.com/docs/languages/markdown)

*Hinweis: Die Benutzeroberflächen von VS Code und Git for Windows können sich durch Updates ändern. Die systemweite Installation setzt die erforderlichen Administratorrechte und die Erlaubnis zur Softwareinstallation voraus. Die normale Nutzung erfolgt ohne erhöhte Rechte.*
