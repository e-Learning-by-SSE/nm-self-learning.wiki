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
3. `npm install`
4. Kopieren von `.env.example` -> `.env`
    - Die `DATABASE_URL` muss von `localhost` auf `dev-db` angepasst werden.
5. `nx serve site`

> Note:
> U.A sind folgende Tools installiert:
> - nx
> - git 
> - node/npm

### Extensions
#### Github CoPilot
TODO