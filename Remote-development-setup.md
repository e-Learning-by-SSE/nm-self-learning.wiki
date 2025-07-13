# Remote Development with Podman & VS Code

We offer remote development setups for some of our developers. This is a guide on how to connect:

## Prerequisites

* VS Code installed locally
* Extensions:

  * Remote - SSH
  * Remote - Containers

---

## Step 1 – Set up SSH Access

### Linux

1. Generate an SSH key (if not already existing):

   ```bash
   ssh-keygen -t ed25519 -C "yourname@yourcompany.com"
   ```

2. Copy the key to the remote host:

   ```bash
   ssh-copy-id spark@<remote-host>
   ```

3. Add the host to your `~/.ssh/config`:

   ```ssh
   Host dev-server
       HostName <remote-host>
       User spark
       IdentityFile ~/.ssh/id_ed25519
   ```

---

## Step 2 – Log in to the Remote Host

Either via terminal or VS Code Remote SSH:

```bash
ssh dev-server
```

---

## Step 3 – Start the Podman Container

On the remote host:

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

## Step 4 – Connect with VS Code

1. In VS Code:

   ```
   F1 → Remote-SSH: Connect to Host
   ```

2. Select the host (e.g. `dev-server`)

3. Once connected:

   ```
   F1 → Dev Containers: Attach to Running Container
   ```

---

## Optional – Handle Secrets Securely

In VS Code:

```json
"terminal.integrated.env.linux": {
  "NPM_TOKEN": "<your-token>"
}
```

Check in the remote terminal:

```bash
echo $NPM_TOKEN
```

