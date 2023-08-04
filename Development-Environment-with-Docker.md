Diese Anleitung beschreibt ein lokales Development-Setup mit Docker. Ziel ist ein einfaches Einrichten aller benötigten Tools mithilfe von Docker. Benötigt werden folgende Tools:
- [Visual Studio Code](https://code.visualstudio.com/) mit diesem [Plugin](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) (wird in einem späteren Schritt auch automatisch angeboten).
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)

## Einrichtung
### A. Docker Desktop
1. Docker Desktop Starten
2. In den Tab `Dev Environment > Create new`
3. Folgende Informationen eintragen:
    - Name auswählen
    - Folgendes GIT Repo: https://github.com/e-Learning-by-SSE/nm-self-learning.git
    - Visual Studio Code als IDE auswählen
4. Nach erfolgreichem installieren, tauchen nun zwei Container auf. "Open in VSCode" beim "app"-Container auswählen

> Note:
> - Verwendet wird das Docker-Image in .docker/Dockerfile. Werden Abhängigkeiten benötigt, können diese dort hinzugefügt werden. 
> - Docker Desktop nutzt Volumes für den Code, dieser bleibt also trotz Stoppen des Containers erhalten
> - Eine Postgres-Datenbank ist automatisch eingerichtet

### B. VSCode
1. Es taucht ein Popup (unten Rechts) auf: "Do you want to install the recommended extensions", diesen mit "Intall" bestätigen. 
2. Ein Terminal öffnen (z.B. Ctrl + Shift + ö)
4. Kopieren von `.env.example` -> `.env`
    - Die `DATABASE_URL` muss von `localhost` auf `dev-db` angepasst werden.
5. Befehl zum vorbereiten der Umgebung: `bash scripts/checkout.sh` (hier wird u.A. ein "git pull" ausgeführt. Der Befehl kann zu Beginn eines Entiwcklungsprozesses ausgeführt werden)
6. Starten: `bash scripts/dev-start.sh`

Bitte achtet darauf, dass die Zeilenenden auf "LF" gestellt sind:
![grafik](https://github.com/e-Learning-by-SSE/nm-self-learning/assets/113825305/9e5d4b7b-0e74-4edf-9a95-3d375bfca8e9)



> Note:
> In dieser Anleitung wird nur der bequemste Weg kurz erklärt. Für eine vollständigere Erklärung, was an welchen Stellen passiert, schaut bitte in 
