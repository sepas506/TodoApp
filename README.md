# TodoApp - Aufgabenverwaltung mit Prioritäten

Eine einfache Beispiel-Anwendung zur Verwaltung von Aufgaben. Dieses Repository wurde im Rahmen der Übung 4 aus Software Engineering im Wintersemester 2026/27 erstellt.

## Aufgaben

- Git-Grundlagen dokumentieren
- Aufgabenliste verwalten
- Prioritäten für Aufgaben ergänzen
- Versionsverwaltung mit Git kennenlernen
- Zusammenarbeit über GitHub demonstrieren

## Antworten zu den Szenarien

### Szenario 1 – Ein neues Projekt erstellen

**Working Directory:** Enthält die Dateien, an denen aktuell gearbeitet wird.

**Staging Area:** Enthält den vorgemerkten Dateistand, der mit dem nächsten Commit gespeichert werden soll.

**Repository:** Speichert die Commits und damit die Versionsgeschichte des Projekts.

**Warum git add?** Mit `git add` werden ausgewählte Änderungen für den nächsten Commit vorgemerkt. Dadurch kann gezielt festgelegt werden, welche Änderungen in einem Commit landen.

**Informationen in einem Commit:** Ein Commit enthält einen gespeicherten Projektzustand, Verweise auf vorherige Commits, Informationen über den Autor und Committer, Zeitangaben, eine Commit-Nachricht und eine eindeutige Commit-ID.

### Szenario 2 – Änderungen nachvollziehen

**git diff:** Zeigt Änderungen im Working Directory gegenüber der Staging Area, die noch nicht für den nächsten Commit vorgemerkt wurden.

**git diff --staged:** Zeigt die Unterschiede zwischen der Staging Area und dem letzten Commit. Dadurch erkennt man, welche Änderungen beim nächsten Commit aufgenommen werden.

**Aussagekräftige Commit-Nachrichten:** Sie machen die Versionsgeschichte verständlich und erleichtern das Nachvollziehen von Änderungen sowie die spätere Fehlersuche.

### Szenario 3 – Einen Fehler rückgängig machen

**git restore:** Stellt eine Datei im Working Directory standardmäßig auf den Stand der Staging Area zurück. Wenn keine vorgemerkten Änderungen vorhanden sind, entspricht dieser dem letzten Commit.

**git restore --staged:** Setzt den vorgemerkten Dateistand standardmäßig auf den letzten Commit zurück, ohne die Änderungen im Working Directory zu verwerfen.

**Welche Änderungen gehen verloren?** Beim Wiederherstellen einer Datei mit `git restore` gehen die nicht vorgemerkten Änderungen im Working Directory verloren. Bereits committete Änderungen bleiben in der Versionsgeschichte erhalten.

### Szenario 4 – Ein neues Feature entwickeln (Branching)

**Warum Branches?** Branches ermöglichen parallele Entwicklung, ohne den stabilen Hauptbranch direkt zu verändern.

**Wechsel zwischen Branches:** Git stellt die Dateien auf den Stand des jeweils ausgewählten Branches um. Nicht committete Änderungen, die beim Wechsel überschrieben würden, können den Branch-Wechsel verhindern.

**Vorteile:** Neue Funktionen können getrennt entwickelt, getestet und anschließend gezielt in den Hauptbranch integriert werden. Dadurch wird das Risiko reduziert, den bestehenden Projektstand zu beeinträchtigen.

### Szenario 5 – Das neue Feature integrieren (Merge)

**Merge:** Git integriert die Änderungen eines Branches in den aktuell ausgecheckten Branch. Dabei können Änderungen automatisch zusammengeführt werden oder Merge-Konflikte entstehen.

**Fast-Forward-Merge:** Wenn der aktuelle Branch ein direkter Vorfahr des zu integrierenden Branches ist, kann der Branch-Zeiger direkt auf den neueren Commit verschoben werden. Dabei wird kein zusätzlicher Merge-Commit benötigt.

**Branch löschen:** Nach erfolgreicher Integration wird der Feature-Branch nicht mehr benötigt und kann zur besseren Übersichtlichkeit gelöscht werden. Die integrierten Commits bleiben in der Versionsgeschichte erhalten.

### Szenario 6 – Einen Merge-Konflikt lösen

**Merge-Konflikt:** Ein Konflikt entsteht, wenn Git Änderungen aus verschiedenen Branches nicht automatisch zusammenführen kann, beispielsweise wenn dieselbe Zeile unterschiedlich geändert wurde.

**Kennzeichnung:** Git kennzeichnet Konfliktbereiche in der betroffenen Datei mit `<<<<<<<`, `=======` und `>>>>>>>`.

**Auflösung:** Die gewünschte Version wird manuell ausgewählt oder aus beiden Änderungen kombiniert. Anschließend werden die Konfliktmarkierungen entfernt. Die Datei wird mit `git add` als gelöst markiert und der Merge mit `git commit` abgeschlossen.

### Szenario 7 – Einen Fehler in der Versionsgeschichte korrigieren

**git revert:** Erzeugt einen neuen Commit, der die Änderungen eines früheren Commits rückgängig macht.

**Warum neuer Commit?** Die bestehende Versionsgeschichte bleibt erhalten und die Rücknahme wird selbst Teil der Historie. Dadurch können Änderungen und deren Rücknahme nachvollzogen werden.

**git revert vs. git reset:** `git revert` erstellt einen neuen rückgängig machenden Commit. `git reset` verschiebt den aktuellen Branch-Zeiger und kann abhängig vom verwendeten Modus auch die Staging Area und das Working Directory verändern. Dadurch können Commits aus der aktuellen Branch-Historie entfernt werden. Bei gemeinsam genutzten Branches ist `git revert` daher häufig die geeignetere Methode.

### Szenario 8 – Änderungen vorübergehend sichern (Stashing)

**git stash:** Speichert nicht committete Änderungen an bereits von Git verwalteten Dateien vorübergehend. Dadurch wird das Working Directory hinsichtlich dieser Änderungen wieder sauber. Neue, noch nicht von Git verwaltete Dateien können mit `git stash -u` zusätzlich gesichert werden.

**Wann sinnvoll?** Wenn man kurzfristig den Branch wechseln oder eine andere Aufgabe bearbeiten muss, ohne die unfertige Arbeit zu committen.

**git stash apply vs. git stash pop:** `apply` stellt einen Stash wieder her und behält ihn in der Stash-Liste. `pop` stellt ihn wieder her und entfernt ihn bei erfolgreicher Anwendung aus der Stash-Liste.

### Szenario 9 – Mit einem Remote-Repository arbeiten

**Lokales vs. Remote-Repository:** Das lokale Repository befindet sich auf dem eigenen Rechner. Das Remote-Repository befindet sich auf einem Server wie GitHub oder GitLab und dient dem Austausch, der Zusammenarbeit und der zentralen Bereitstellung des Projekts.

**git fetch vs. git pull:** `git fetch` lädt neue Informationen und Commits vom Remote-Repository herunter, ohne diese automatisch in den aktuellen lokalen Branch zu integrieren. `git pull` lädt die Änderungen herunter und integriert sie anschließend in den aktuellen Branch.

**git push:** Überträgt lokale Commits und aktualisiert die entsprechenden Branch-Referenzen auf dem konfigurierten Remote-Repository. Dadurch werden die Änderungen anderen Entwicklern zugänglich gemacht.

### Szenario 10 – Zusammenarbeit im Team (Pull- bzw. Merge-Requests)

**Parallele Zusammenarbeit:** Mehrere Entwickler arbeiten in eigenen lokalen Repositories und auf getrennten Feature-Branches. Sie übertragen ihre Änderungen auf ein gemeinsames Remote-Repository. Dadurch können sie gleichzeitig an unterschiedlichen Funktionen arbeiten, ohne den Hauptbranch direkt zu verändern.

**Pull Requests / Merge Requests:** Sie ermöglichen die Überprüfung und Diskussion von Änderungen, bevor diese in den Hauptbranch integriert werden. Andere Entwickler können die Änderungen kontrollieren, Kommentare hinterlassen und Verbesserungsvorschläge machen. Eventuelle Merge-Konflikte können vor der Integration gelöst werden.

**Stabiler Hauptbranch:** Der Hauptbranch sollte möglichst jederzeit einen funktionierenden Stand enthalten, damit andere Entwickler zuverlässig darauf aufbauen können. Die Entwicklung in separaten Branches und die Überprüfung über Pull Requests helfen dabei, die Stabilität des Hauptbranches zu gewährleisten.

## Praktische Durchführung von Szenario 9

- Ein Remote-Repository wurde auf GitHub erstellt.
- Das lokale Repository wurde mit dem Remote-Repository verbunden.
- Der lokale Hauptbranch wurde auf GitHub übertragen.
- Eine Änderung wurde direkt über die GitHub-Weboberfläche vorgenommen und committet.
- Die Remote-Änderung wurde mit `git pull` lokal übernommen.
- Eine weitere lokale Änderung wurde in `todo.txt` vorgenommen und committet.
- Die lokalen und zwischenzeitlich entstandenen Remote-Änderungen wurden zusammengeführt.
- Der aktuelle Projektstand wurde erfolgreich auf GitHub übertragen.

## Praktische Durchführung von Szenario 10

### Teammitglieder

- Entwickler A: `sepas506`
- Entwickler B: `josipk1251`

### Feature-Branches

- Entwickler A: `feature-a`
- Entwickler B: `feature-b`

Beide Entwickler arbeiteten mit getrennten GitHub-Accounts und eigenen lokalen Repositories.

Auf beiden Feature-Branches wurden jeweils zwei eigene Commits erstellt und anschließend auf das gemeinsame Remote-Repository übertragen.

### Commits von Entwickler A

- `c6a382c` – Szenario 10: Entwickler A - Funktion beginnen
- `7e2e943` – Szenario 10: Entwickler A - Funktion erweitern

### Commits von Entwickler B

- `c31485d` – Szenario 10: Entwickler B - Funktion beginnen
- `db7050e` – Szenario 10: Entwickler B - Funktion erweitern

### Pull Requests

- Pull Request #1: Entwickler B - Teamfunktion
- Pull Request #2: Entwickler A - Teamfunktion

Beide Pull Requests wurden erfolgreich in den Hauptbranch `main` integriert.

### Merge-Konflikt

Bei der Integration von `feature-a` entstand ein Merge-Konflikt, da beide Entwickler Änderungen an derselben Stelle in `todo.txt` vorgenommen hatten.

Der Konflikt wurde über die GitHub-Weboberfläche gelöst. Dabei wurden die Änderungen beider Entwickler beibehalten und die Konfliktmarkierungen entfernt.

Anschließend wurde der Pull Request erfolgreich gemergt.

### Abschließende Synchronisierung

Beide Entwickler wechselten zurück auf den Hauptbranch `main` und synchronisierten ihre lokalen Repositories mit `git pull`.

Die abschließende Überprüfung mit `git status` bestätigte, dass beide lokalen Repositories auf dem aktuellen Stand des Remote-Repositories waren und keine offenen lokalen Änderungen enthielten.

## Abgabehinweis

Die Commit-Nachrichten sind nach Szenarien benannt, damit die einzelnen Übungsschritte in der Versionsgeschichte nachvollziehbar sind.

Die Antworten auf die Fragen zu allen zehn Szenarien sind versioniert in dieser README.md enthalten.

Die praktische Zusammenarbeit der beiden Entwickler ist anhand der Feature-Branches, der Commits, der Pull Requests und der Konfliktauflösung nachvollziehbar.

## Remote-Repository

https://github.com/sepas506/TodoApp
