## Tools
Notwendige Programme:
1. NPM (z.B. ArchLinux `pacman -S npm` oder Windows: https://nodejs.org/en/download/)
2. Docker

Dann `nx` installieren:
```
npm -g install nx
cd project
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