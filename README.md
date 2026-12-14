# TodoApp - Aufgabenverwaltung mit Prioritäten

Eine einfache Beispiel-Anwendung zur Verwaltung von Aufgaben. Dieses Repository wurde im Rahmen der Übung 4 aus Software Engineering erstellt.

## Aufgaben

- Git-Grundlagen dokumentieren
- Aufgabenliste verwalten
- Prioritäten für Aufgaben ergänzen

## Antworten zu den Szenarien

### Szenario 1

**Working Directory:** Enthält die Dateien, an denen aktuell gearbeitet wird.

**Staging Area:** Enthält die Änderungen, die mit dem nächsten Commit aufgenommen werden sollen.

**Repository:** Speichert die Commits und damit die Versionsgeschichte des Projekts.

**Warum git add?** Mit `git add` werden ausgewählte Änderungen für den nächsten Commit vorgemerkt. Dadurch kann gezielt festgelegt werden, welche Änderungen in einem Commit landen.

**Informationen in einem Commit:** Ein Commit enthält den gespeicherten Projektzustand, die zugehörigen Änderungen, Autor, Zeitpunkt, Commit-Nachricht und eine eindeutige Commit-ID.

### Szenario 2

**git diff:** Zeigt Änderungen im Working Directory, die noch nicht in der Staging Area liegen.

**git diff --staged:** Zeigt Änderungen, die bereits in der Staging Area liegen und beim nächsten Commit aufgenommen werden.

**Aussagekräftige Commit-Nachrichten:** Sie machen die Versionsgeschichte verständlich und erleichtern das Nachvollziehen von Änderungen.

### Szenario 3

**git restore:** Stellt Änderungen im Working Directory auf Basis des letzten Commit-Stands wieder her. Nicht gespeicherte Änderungen können dabei verloren gehen.

**git restore --staged:** Entfernt Änderungen aus der Staging Area, ohne die Änderungen im Working Directory zu verwerfen.

**Welche Änderungen gehen verloren?** Beim Wiederherstellen einer Datei mit `git restore` gehen die nicht committeten Änderungen dieser Datei verloren.

### Szenario 4

**Warum Branches?** Branches ermöglichen parallele Entwicklung, ohne den stabilen Hauptbranch direkt zu verändern.

**Wechsel zwischen Branches:** Git stellt die Dateien auf den Stand des jeweils ausgecheckten Branches um. Nicht gespeicherte, konfliktträchtige Änderungen können den Wechsel verhindern.

**Vorteile:** Features können getrennt entwickelt, getestet und anschließend gezielt integriert werden.

### Szenario 5

**Merge:** Git integriert die Änderungen eines Branches in den aktuell ausgecheckten Branch.

**Fast-Forward-Merge:** Wenn der Zielbranch keine eigenen neuen Commits seit dem Ausgangspunkt hat, kann der Branch-Zeiger direkt auf den neueren Commit verschoben werden.

**Branch löschen:** Nach erfolgreicher Integration wird der Feature-Branch nicht mehr benötigt und kann zur Übersichtlichkeit gelöscht werden.

### Szenario 6

**Merge-Konflikt:** Ein Konflikt entsteht, wenn Git Änderungen aus verschiedenen Branches nicht automatisch zusammenführen kann, z. B. wenn dieselbe Zeile unterschiedlich geändert wurde.

**Kennzeichnung:** Git kennzeichnet Konfliktbereiche in der Datei mit `<<<<<<<`, `=======` und `>>>>>>>`.

**Auflösung:** Die gewünschte Version wird manuell ausgewählt bzw. kombiniert. Danach wird die Datei mit `git add` als gelöst markiert und der Merge mit `git commit` abgeschlossen.

### Szenario 7

**git revert:** Erzeugt einen neuen Commit, der die Änderungen eines früheren Commits rückgängig macht.

**Warum neuer Commit?** Die bestehende Versionsgeschichte bleibt erhalten und die Rücknahme wird selbst Teil der Historie.

**git revert vs. git reset:** `git revert` erstellt einen neuen rückgängig machenden Commit. `git reset` verschiebt Zeiger und kann Commits aus der aktuellen Branch-Historie entfernen bzw. Änderungen anders behandeln.

### Szenario 8

**git stash:** Speichert nicht committete Änderungen vorübergehend, sodass das Working Directory wieder sauber ist.

**Wann sinnvoll?** Wenn man kurzfristig den Branch wechseln oder eine andere Aufgabe bearbeiten muss, ohne die unfertige Arbeit zu committen.

**git stash apply vs. git stash pop:** `apply` stellt einen Stash wieder her und behält ihn in der Stash-Liste. `pop` stellt ihn wieder her und entfernt ihn bei erfolgreicher Anwendung aus der Stash-Liste.

### Szenario 9

**Lokales vs. Remote-Repository:** Das lokale Repository liegt auf dem eigenen Rechner. Das Remote-Repository liegt auf einem Server wie GitHub oder GitLab und dient dem Austausch und der Sicherung.

**git fetch vs. git pull:** `git fetch` lädt neue Informationen und Commits vom Remote, ohne die aktuelle Branch automatisch zu integrieren. `git pull` lädt die Änderungen und integriert sie anschließend in den aktuellen Branch.

**git push:** Überträgt lokale Commits eines Branches auf das konfigurierte Remote-Repository.

### Szenario 10

**Parallele Zusammenarbeit:** Mehrere Entwickler arbeiten in eigenen Branches und übertragen ihre Änderungen auf das gemeinsame Remote-Repository. Dadurch können sie gleichzeitig an unterschiedlichen Funktionen arbeiten.

**Pull Requests / Merge Requests:** Sie ermöglichen die Überprüfung und Diskussion von Änderungen, bevor diese in den Hauptbranch integriert werden.

**Stabiler Hauptbranch:** Der Hauptbranch sollte möglichst jederzeit einen funktionierenden Stand enthalten, damit andere Entwickler zuverlässig darauf aufbauen können.

## Abgabehinweis

Die Commit-Nachrichten sind nach Szenarien benannt, damit die einzelnen Übungsschritte in der Historie nachvollziehbar sind.

- Entwickler A: Teamfunktion umgesetzt
- Szenario 9: Änderung direkt über GitHub vorgenommen.
