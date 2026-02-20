# git-einfuehrung

## Warum brauchen wir Versionskontrolle?
Versionskontrolle ist ein System, das Änderungen an einer Datei oder einem Satz von Dateien über die Zeit hinweg aufzeichnet, sodass man später spezifische Versionen abrufen kann. Sie erleichtert die Zusammenarbeit, bietet eine Sicherung gegen Fehler und zeigt eine klare und prägnante Geschichte unseres Projekts.

## Der Unterschrift konfigurieren

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

## Ein Repo erstellen

Navigiere zu einem Ordner, der als unser Repo dienen soll. Mit dem folgenden Befehl wird dort ein Repo initialisiert:

``` bash
git init
```

Bei Git arbeiten wir mit Branches. Branches erlauben uns, unsere Arbeit "separat" zu erledigen und dann mit der Hauptversion des Codes zusammenzubringen. Regelmäßig, wenn ein Repo initialisiert wird, wird ein Hauptbranch erstellt – entweder main oder bei älteren Systemen master. Um vom Hauptbranch abzuzweigen, wird folgender Befehl verwendet.

``` bash
git branch <branch_name> // erstellt ein neues Branch
git checkout -b <branch_name> // erstellt das Branch und wechselt auf ihn

// Um nur zu einem anderen Branch zu wechselen
git checkout <branch_name>
git checkout - // wechselt auf den vorherigen Branch
```

## Commits

Mit Commits werden unsere Veränderungen registriert. Commits werden durch einen Hashcode identifiziert und sollen auch eine Nachricht erhalten, die die Veränderungen beschreibt. Am Anfang, wenn wir etwas verändern, werden die geänderte Dateien als untracked bezeichnet. Diese müssen tracked (oder staged) werden  vor dem Commit:

```bash
git add . // alle Dateien werden staged
git add index.html functions.js index.css // nur diese Dateien werden staged

git status // zeigt uns den Status unserer geänderten Dateien 

git commit -m 'feat: First commit in my repo!' // einer Commit mit einem Nachricht (commit message) drin

git log // zeigt uns die Commit-Geschichte (commit history)
```

## Remotes

Um unsere Arbeit zu synchronisieren, müssen wir ein Remote (Origin) hinzufügen – das ist das Haupt-Repository, das auf irgendeiner Plattform (Github, Gitlab) gehostet wird und oft von mehreren Entwicklern unterstützt wird. 

```bash
git remote add origin https://github.com/user/repo.git 

git remote -v // dadurch wird überprüft, ob alles richtig mit dem Repo konfiguriert wird

git push -u origin main // unseren lokalen main wird mit dem Remote-Main verknüpft und synchronisiert
git push -u origin <your-branch-name> // unser Branch ist jetzt auf Remote

git pull origin // letzten Änderungen lokal synchronisieren
```

Regelmäßig müssen wir zuerst ein schon existierendes Repo klonieren.

```bash
git clone <repository-url>
```

Das Repo-URL steht im Github Repo. 

**Wichtig für Mac-Nutzer!**
Bei Macs ist es unmöglich durch HTTPS ein Repo zu klonieren wegen Sicherheitsgründen. Deshalb soll ein SSH-Schlüssel erstell werden. Das passiert lokal an der Maschine und muss auf dem Github-Account hochgeladen werden.
Ein detailtes Guide hier:
1) SSH-Schlüssel erstellen --> [Generating a SSH key](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key)
2) Auf Github Schlüssel hochladen --> [Adding a new SSH key to your account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account#adding-a-new-ssh-key-to-your-account) 
3) Dann einfach das SSH-URL kopieren für den git clone Befehl


## Merges und Merge-Konflikten

Oft werden wir die Arbeit anderer in unsere eigene integrieren müssen. In Fällen, in denen wir mit unseren Kollegen an unterschiedlichen Dateien gearbeitet haben, wird dies durch einen git pull-Befehl problemlos funktionieren. Wenn wir jedoch die Arbeit anderer abrufen, könnte dieselbe Datei auf zwei verschiedene Arten bearbeitet worden sein. In diesem Fall tritt ein Merge-Konflikt auf.Merge-Konflikte können auch auftreten, wenn wir versuchen, manuell zu mergen. In beiden Fällen muss der Konflikt gelöst werden, damit der Merge erfolgreich abgeschlossen werden kann. Dies kann über das Kommandozeilen-Terminal erfolgen, aber es ist am besten, eine GUI zu verwenden, die eingehende und aktuelle Änderungen hervorhebt.

```bash
git merge <branch_name> // dieses Branch wir in inserem gemerged

git merge --abort // das Merge komplett abbrechen (wir gehen in den Zustand vor dem Merge) - die Konflikte bleiben aber ungelöst
```

Immer aufpassen, die aktuellste Version eines Branches in unserem zu mergen (oder von der aktuellesten Version abzuzweigen).

## Ein Commit rücksetzen

Manchmal treten Fehler auf. Entweder haben wir versehentlich etwas committet, etwas vergessen oder wir haben schlichtweg einen Fehler im Code gemacht, der rückgängig gemacht werden muss. Wir können Commits rückgängig machen, aber es gibt verschiedene Befehle, die unterschiedliche Dinge bewirken.

```bash
git commit --amend // erlaubt uns den Nachricht zu korrigieren und vergessene Dateien zu addieren

git reset --soft <commit_hash> // geht zu dem gegebenen Commit zurück, löscht die Geschichte und lässt die Änderungen aus den gelöschten Commits als staged bleiben
git reset --mixed <commit_hash> // geht zu dem gegebenen Commit zurück, löscht die Geschichte und lässt die Änderungen aus den gelöschten Commits als unstaged bleiben
git reset --hard <commit_hash> // geht zu dem gegebenen Commit zurück, löscht die Geschichte und die Änderungen aus den gelöschten Commits

git revert <commit_hash> // nur für schon synchronisierte Änderungen - setzt den Commit zurück und macht einen neuen Commit mit dem Rücksetzen
```


