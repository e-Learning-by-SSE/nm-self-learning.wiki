# Required Tools
## NodeJS (including NPM)
We use the latest LTS release (even version numbers).
Installation:
* Windows: Visit & download NodeJS from https://nodejs.org/en/download/
* ArchLinux: `pacman -S npm`

Further, we use the [nx](https://www.npmjs.com/package/nx)-build system, which can be installed via npm. For this you need to execute the following command (required administration privileges):
```
npm -g install nx
```

## Docker
Auxiliary applications (database, authentication server) are shipped and executed as Docker images. Therefore, you need a Docker.

### Installation (Windows)
Please check that you use WSL 2. [This manual](https://learn.microsoft.com/de-de/windows/wsl/install) shows how to do that. Further, we suggest to use [Docker Desktop](https://www.docker.com/products/docker-desktop/). Before starting Docker for the first time after boot, you need to ensure that the Docker service is started. This can either be done via WSL (by starting the Linux service) or be starting the Docker application, if Docker Desktop is installed.

### Execution
After Docker was installed, you can start the auxiliary services with the following command, before you start the self-learning application:
```
docker compose -f compose-dev.yml up
```

## Setup
```
mv .env.example .env
```
Die Werte in der .env Anpassen. Die Standard-Werte für die Datenbank in der Beispiel-env müssen für das docker-dev setup nicht angepasst werden.
Allerdings muss ein Nextauth-Secret eingetragen werden:
```
openssl rand -base64 32 online
```


## Build
```
npm install
nx build
```

## Run
```
docker compose -f compose-dev.yml up -d
nx serve site
```