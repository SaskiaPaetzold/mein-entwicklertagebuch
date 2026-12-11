# Tag 1 – GitHub

## Was gelernt?

Heute habe ich gelernt, wie Git und GitHub zusammenarbeiten. Git verwaltet die Versionen meiner Dateien lokal auf meinem Rechner, GitHub speichert das Repository online. Mit `git clone` hole ich ein Repository von GitHub auf meinen Rechner. Mit `git add`, `git commit` und `git push` bringe ich meine Änderungen Schritt für Schritt wieder zurück auf GitHub.

## Welches Problem?

Mein Projektordner war leer und noch nicht mit meinem Repository auf GitHub verbunden. Stattdessen lag er in einem anderen Git-Repository in meinem Home-Ordner, das zu einem ganz anderen Projekt gehört. Meine Dateien wären dadurch im falschen Repository gelandet.

## Wie gelöst?

Mit `git rev-parse --show-toplevel` und `git remote -v` habe ich geprüft, zu welchem Repository der Ordner gehört. Danach habe ich mein Repository `mein-entwicklertagebuch` mit `git clone` direkt in den leeren Ordner geholt. Jetzt hat der Ordner sein eigenes Repository, und meine Commits landen im richtigen Projekt auf GitHub.
