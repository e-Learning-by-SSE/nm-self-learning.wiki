# Remote-Entwicklung mit Podman & VS Code

We offer remote development setups for some of our developers. this is a guide to connect to it:

## Voraussetzungen

* VS Code lokal installiert
* Extensions:

  * Remote - SSH
  * Remote - Containers

---

## Schritt 1 – SSH Zugang einrichten

### Linux

1. SSH-Key erzeugen (falls nicht vorhanden):

   ```bash
   ssh-keygen -t ed25519 -C "deinname@deinefirma.de"
   ```

2. Schlüssel auf Remote-Host kopieren:

   ```bash
   ssh-copy-id spark@<remote-host>
   ```

3. Host in `~/.ssh/config` eintragen:

   ```ssh
   Host dev-server
       HostName <remote-host>
       User spark
       IdentityFile ~/.ssh/id_ed25519
   ```

---

## Schritt 2 – Auf Remote-Host einloggen

Per Terminal oder VS Code Remote SSH:

```bash
ssh dev-server
```

---

## Schritt 3 – Podman-Container starten

Auf dem Remote-Host:

```bash
podman run -d \
  --name selflearn-sse \
  --init \
  --userns=keep-id:uid=1001,gid=1001 \
  -v /home/spark/devenv/nm-self-learning:/code:U \
  ghcr.io/e-learning-by-sse/dev-env-javascript:latest \
  sleep infinity
```

---

## Schritt 4 – VS Code verbinden

1. In VS Code:

   ```
   F1 → Remote-SSH: Connect to Host
   ```

2. Host auswählen (z. B. `dev-server`)

3. Nach Verbindungsaufbau:

   ```
   F1 → Dev Containers: Attach to Running Container
   ```

---

## Optional – Secrets sicher handhaben

In VS Code:

```json
"terminal.integrated.env.linux": {
  "NPM_TOKEN": "<dein-token>"
}
```

Im Remote-Terminal prüfen:

```bash
echo $NPM_TOKEN
```

