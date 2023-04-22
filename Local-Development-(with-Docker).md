Diese Anleitung beschreibt ein lokales Development-Setup mit Docker. Ziel ist ein einfaches Einrichten aller benötigten Tools mithilfe von Docker. Benötigt werden folgende Tools:

- Visual Studio Code
- Docker Desktop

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
3. `npm install` wenn hierbei ein Fehler geworfen wird, mit dem `--unsafe-perm=true --allow-root` Parameter einmalig ausführen und ggf. wiederholen.
4. `nx serve site`

> Note:
> U.A sind folgende Tools installiert:
> - nx
> - git 
> - node/npm

### Extensions
VSCode-Erweiterungen müssen nun immer im Cotnainer install

