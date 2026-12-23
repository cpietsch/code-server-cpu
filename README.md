# Devbox — Dev Container for Coolify

A Tailscale-accessible dev container running on your Coolify host, with Python, Node, Docker CLI (against an isolated DinD daemon), an SSH server for Cursor/VS Code Remote, and the usual tools (git, gh, uv, pnpm, ripgrep, zsh, tmux).

## Architecture

```
Laptop ──tailnet──► tailscale container ◄── shared netns ──► dev container (sshd)
                     (NET_ADMIN, tun)                              │
                                                                   │ TCP+TLS
                                                                   ▼  localhost:2376
                                                             dind container
                                                             (rootless, isolated)
                                                                   │
                                                          devbox-dind-rootless-data
                                                             (own images/containers)
```

Key design decisions:

- **No port publishing on the host.** The SSH port is only reachable through the tailnet. No attack surface on the public IP.
- **Tailscale as a sidecar**, not baked into the dev image. Clean lifecycle (Tailscale update ≠ image rebuild), and the dev container needs no NET_ADMIN capabilities.
- **Docker-in-Docker as a sidecar.** An isolated, dedicated daemon. The dev container talks to it via TCP+TLS (`localhost:2376` via the shared network namespace) and has *no* access to the host Docker or Coolify. The daemon runs **rootless**: root inside its containers is an unprivileged user on the host. All containers still share the host's kernel, so this is not as strong as a VM (see [Security](#security)).
- **Claude Code is not baked into the image.** Install it after first login with `npm i -g @anthropic-ai/claude-code`. Updates are then `npm update -g` instead of an image rebuild.

## Deployment in Coolify

1. Create a Git repo with `Dockerfile`, `sshd_dev.conf`, `entrypoint.sh`, and `docker-compose.yml` (exactly the files from this folder).
2. In Coolify: **Project → + New Resource → Docker Compose Empty** (or "Application" → "Docker Compose" if building from Git).
3. Paste the Compose file or connect the Git repo.
4. Set the following **Environment Variables** in the Coolify UI:

   | Variable | Example / Notes |
   |---|---|
   | `TS_AUTHKEY` | `tskey-auth-...` from https://login.tailscale.com/admin/settings/keys. Recommended: *Reusable*, do NOT set *Ephemeral* (you want to keep the host), enable *Pre-approved* if you use device approval. |
   | `TS_HOSTNAME` | `devbox` (or whatever you want to appear in your tailnet) |
   | `SSH_AUTHORIZED_KEYS` | Your public keys, one per line. Contents of `~/.ssh/id_ed25519.pub` |

5. Deploy. On first start Coolify builds the image, both containers come up, and Tailscale registers the device.

## Initial Setup After First Deploy

### Find your tailnet hostname

Your [Tailscale admin panel](https://login.tailscale.com/admin/machines) will show a device named `devbox`. Note down the MagicDNS name (e.g. `devbox.tail-scales.ts.net`).

### Test the SSH connection

On your laptop (Tailscale must also be running there):

```bash
ssh dev@devbox           # MagicDNS is enough if enabled
# or
ssh dev@devbox.<tailnet>.ts.net
```

On first connect you confirm the host key (it is persisted in the `devbox-sshhostkeys` volume, so it survives rebuilds).

### `~/.ssh/config` on your laptop

```ssh-config
Host devbox
    HostName devbox.<tailnet>.ts.net
    User dev
    ServerAliveInterval 30
```

After that, in Cursor/VS Code: **Remote-SSH: Connect to Host... → devbox**.

### Install Claude Code

After SSH-ing in:

```bash
npm i -g @anthropic-ai/claude-code
claude --version
claude   # first login with your Anthropic account
```

Authentication runs interactively via an OAuth flow in the browser. Since you are using SSH, `claude` prints a URL that you open on your laptop.

### Workspace

Your code goes in `/home/dev/workspace` — it lives on its own Docker volume and survives rebuilds and updates. Example:

```bash
cd ~/workspace
gh auth login          # once
gh repo clone me/project
cd project
uv venv && source .venv/bin/activate    # for Python
pnpm install                             # for Node
```

## Docker Access

The dev container talks to the DinD daemon — **not** the Coolify host. Containers you start here are invisible to Coolify, and the daemon has no root rights on the host.

```bash
docker info        # shows the dind daemon, not the host
docker ps          # only containers YOU started in dind
docker run --rm hello-world
```

The TLS client certificates for the handshake are mounted read-only at `/certs/client/`. `DOCKER_HOST`, `DOCKER_TLS_VERIFY`, and `DOCKER_CERT_PATH` are automatically exported into interactive shells — no configuration needed.

**Where are my images?** In the `devbox-dind-rootless-data` volume. They survive dev container rebuilds and restarts, and are only gone if you explicitly delete the volume.

**If you need the host Docker** (e.g. to tail a Coolify container log): `docker -H unix:///var/run/docker.sock …` won't work — the socket is intentionally not mounted. For those cases, SSH directly to the host or use the Coolify UI.

### Host prerequisites for rootless Docker

The Coolify host must allow unprivileged user namespaces. Ubuntu 23.10 and later restrict them by default. Check on the **host**:

```bash
sysctl kernel.apparmor_restrict_unprivileged_userns
```

If it prints `= 0` or "No such file", there is nothing to do. If it prints `= 1`, allow them for rootlesskit only (adapted from [Docker's docs](https://docs.docker.com/engine/security/rootless/troubleshoot/) to the path used in the image):

```bash
sudo tee /etc/apparmor.d/usr.local.bin.rootlesskit <<'EOF'
abi <abi/4.0>,
include <tunables/global>

/usr/local/bin/rootlesskit flags=(unconfined) {
  userns,
  include if exists <local/usr.local.bin.rootlesskit>
}
EOF
```

```bash
sudo systemctl restart apparmor.service
```

If `dind` does not start, check its log for a `rootlesskit` "operation not permitted" error. The dev container and SSH keep working in the meantime; only `docker` is unavailable.

### Other architectures

Images for the host's own architecture build and run without any setup. To build or run images for another one (e.g. arm64 on an x86 host), register the emulator once on the **host**, and again after a host reboot:

```bash
docker run --rm --privileged tonistiigi/binfmt --install arm64
```

Then, in the devbox:

```bash
docker build --platform linux/amd64,linux/arm64 -t myimage .
docker run --rm --platform linux/arm64 myimage
```

Use the default builder. Emulated builds are much slower than native ones.

### Limits of the rootless daemon

- `--memory`, `--cpus` and `--pids-limit` on containers may be ignored. Set limits on the `dind` service in the Compose file instead.
- Networking is slower than with a rootful daemon.
- Containers that need real host privileges (host devices, kernel modules) do not work, and `--privileged` containers may fail to start.

### Upgrading from the privileged `dind`

The rootless daemon starts with empty volumes, so images, containers and volumes from the old daemon are not carried over. The old `devbox-dind-data` and `devbox-dind-certs` volumes stay on the host (Coolify may prefix their names). Delete them once you are sure you need nothing from them.

## Security

The devbox is meant for **supervised** Claude Code sessions, where you approve what Claude does. It is not a sandbox for unattended agents: Anthropic's [containment guide](https://support.claude.com/en/articles/17316105-agent-containment-best-practices-sandboxing-private-beta) asks for a separate kernel per agent, blocked outbound traffic and no credentials inside.

Anything running in the devbox can use the logins stored in `/home/dev` and reach the internet and your tailnet. To limit that:

- **Tailscale ACLs**: let your laptop reach the devbox, but do not let the devbox open connections to your other machines.
- **GitHub**: log in with a fine-grained token restricted to the repos you work on, not your full account.
- **SSH agent forwarding** is disabled in `sshd_dev.conf`. Keep it that way.
- **Separate VM**: running this stack on a host without Coolify and production apps is the strongest improvement.

## Resources

The dev container itself is lean (~1–2 GB RAM at idle, CPU only under load). On a 12 GB / 6-core host there is plenty left for Coolify and deployments. If you want, add resource limits to the `dev` service in the Compose file:

```yaml
    deploy:
      resources:
        limits:
          cpus: "4"
          memory: 8g
```

## Updates

- **Update Node/Python/tools**: trigger a redeploy in Coolify (rebuild image). Workspace and home volumes are preserved.
- **Update Tailscale**: redeploy only the `tailscale` service; the dev container stays live.
- **Update Claude Code**: `npm update -g @anthropic-ai/claude-code` inside an SSH session.

## Troubleshooting

- **SSH not working**: check the Coolify logs for the `dev` service to confirm `sshd` is running. Check the `tailscale` service to confirm it authenticated (`tailscale status`).
- **Coolify stays on "unknown"**: every service needs a healthcheck or Coolify will not mark the stack healthy. `dev` checks `pgrep -x sshd`. It can stay `starting` for up to 90s while the entrypoint waits for DinD certs.
- **`docker: Cannot connect to the Docker daemon`**: DinD is still starting up or the certs have not been written yet. Check `docker compose logs dind` in Coolify. After a reboot it takes a few seconds for the daemon to become ready.
- **`docker: tls: failed to verify certificate`**: The cert volume (`devbox-dind-rootless-certs`) was manually cleared or is inconsistent between the dind and dev containers. Restart both containers so dind generates fresh certs that the dev container can pick up.
- **Host key warning on laptop after rebuild**: should not happen with the host-key volume. If it does: `ssh-keygen -R devbox` on the laptop, then reconnect once.
- **Tailscale container restarting in a loop**: usually an expired or invalid `TS_AUTHKEY`. Generate a new key, update the env var, redeploy.
- **DinD volume too large**: `docker system prune -a` inside the dev container cleans up the DinD daemon and leaves the host Docker untouched.
