# Mosaic OMS on-prem box

Runs Mosaic OMS on a single Linux machine at the church instead of AWS.
Auth0 stays as-is. The database is MySQL in a container on the box.

```
 developer pushes to main
        │
        ├─► GitHub Actions builds image ──► ghcr.io/milesressler/mosaic-oms:main
        │
        └─► deploy/onprem/** (scripts + config) stays in git
                                   ▲
 church box (every 5 min, outbound only) ──┘  git pull + docker pull
        │   changed? → backup DB → deploy → health check → rollback if unhealthy
        ▼
  caddy (HTTPS) or cloudflared ─┬─► Mosaic app ─► mysql (/var/lib/mosaic/mysql)
                                └─► other apps (Tomcat, ...) via /etc/mosaic/caddy.d
```

The box only makes **outbound** connections. Nothing needs to reach into the
church network to deploy or reconfigure it.

---

## For the church admin

### Install (once)

You need: Ubuntu 24.04 (or 22.04 / Debian 12), 2+ CPU cores, 20 GB+ disk, and
4 GB RAM for Mosaic alone, **8 GB if other apps (e.g. Tomcat) share the box**.

```bash
curl -fsSL https://raw.githubusercontent.com/milesressler/mosaic-oms/main/deploy/onprem/install.sh | sudo bash
```

It asks for:

1. **Hostname**: the address people type, e.g. `portal.mosaicstreetministry.com`.
   Point that DNS name at the church's public IP (caddy) or set it up in
   Cloudflare (cloudflared).
2. **caddy or cloudflared**:
   * `caddy`: forward ports **80 and 443** on the router to this box. Certificates are automatic.
   * `cloudflared`: no router changes. Needs a Cloudflare Tunnel token from the developer.
3. **Email**: for certificate expiry notices (caddy only).
4. **Tailscale**: say yes if the developer may need to help remotely.

At the end it prints a **public key** (`age1...`). Send it to the developer.
It is not a password and it's fine to email.

### Day to day

There's nothing to do. Every night:

* **Ubuntu security updates** install themselves. If one needs a reboot, it happens at 4am
  and everything starts back up on its own.
* **Mosaic updates** install within ~5 minutes of the developer releasing them
  (plus a routine weekly rebuild early Monday morning).
* **MySQL and Caddy patch releases** are applied weekly between 3 and 5am, after a backup.
* **The database is backed up.**

Once, for free extra years of updates: `sudo pro attach` (sign up at
[ubuntu.com/pro](https://ubuntu.com/pro), free for up to 5 machines).

| Command | What it does |
|---|---|
| `mosaic status` | Running version, health, last backup |
| `sudo mosaic logs app` | Live app logs (Ctrl-C to quit) |
| `sudo mosaic restart` | Restart everything |
| `sudo mosaic rollback` | Go back to the previous version if a new one misbehaves |
| `sudo mosaic backup` | Take a database backup now |
| `sudo mosaic override` | Change a setting locally (wins over the developer's config) |
| `sudo mosaic sites` | Check and apply site files for other apps (see below) |

Backups are in `/var/lib/mosaic/backups` (30 days kept). **Copy them off the
box regularly** (USB drive, NAS, cloud). A dead disk with no offsite copy loses
everything.

### Where things live

| Path | What |
|---|---|
| `/etc/mosaic/box.env` | This box's settings and generated DB passwords. Keep private. |
| `/etc/mosaic/age.key` | Key that unlocks the developer's encrypted settings. Keep private; back it up. |
| `/etc/mosaic/override.env` | Your local overrides (`mosaic override`) |
| `/etc/mosaic/caddy.d/` | HTTPS sites for other apps on this box |
| `/var/lib/mosaic/mysql` | The database |
| `/var/lib/mosaic/backups` | Nightly dumps |
| `/opt/mosaic/src` | Managed copy of the code. **Don't edit**: it is reset on every update. |

### Hosting other apps on this box (e.g. Tomcat)

Caddy owns ports 80/443 and is the front door for **every** site on the box,
not just Mosaic. To put another app behind it with automatic HTTPS:

**1. Run the app.** The easiest way is in Docker on the shared `web` network. For a
Tomcat app shipped as a `.war`:

```bash
sudo mkdir -p /srv/tomcat/webapps
sudo cp myapp.war /srv/tomcat/webapps/ROOT.war     # ROOT = served at "/"
sudo docker run -d --name tomcat --network web --restart unless-stopped \
  --memory 2g -v /srv/tomcat/webapps:/usr/local/tomcat/webapps \
  tomcat:10.1-jdk21-temurin
```

No ports are published, so it is only reachable through Caddy. To deploy a new
WAR, copy it over `ROOT.war` and Tomcat reloads it. To update Tomcat itself:
`sudo docker pull tomcat:10.1-jdk21-temurin`, then `docker rm -f tomcat` and run the
command above again.

<details><summary>Prefer Tomcat installed directly with apt?</summary>

```bash
sudo apt install tomcat10      # listens on 8080. Mosaic uses 18080, so no clash.
```
In the site file below, use `reverse_proxy host.docker.internal:8080`.
Then make sure 8080 is **not** open to the internet (router/firewall), so all
traffic goes through Caddy's HTTPS. Ubuntu's automatic updates keep the
package patched (with `pro attach` for packages from "universe").
</details>

**2. Add a site file**: `/etc/mosaic/caddy.d/tools.caddy`

```
tools.mosaicstreetministry.com {
    reverse_proxy tomcat:8080
}
```

**3. Point DNS** for that hostname at the box, then run `sudo mosaic sites`.

`mosaic sites` checks the file before applying it. If there's a mistake it
names the file and the line, and leaves the current sites running, so a typo
can't take Mosaic (or anything else) offline.

If the other app needs a database, give it its own MySQL container or
database. Don't put it in Mosaic's database.

---

## For the developer

### One-time setup

1. **Make the image pullable.** After the first run of `.github/workflows/onprem-image.yml`,
   open the `mosaic-oms` package on GitHub → Package settings → change visibility to **Public**.
   It contains nothing secret. If you'd rather keep it private, put a PAT with
   `read:packages` in `REGISTRY_USER`/`REGISTRY_TOKEN` in the box's `/etc/mosaic/box.env`.

2. **Create your own age key** (once, on your laptop):
   ```bash
   brew install sops age          # or apt install age + sops release binary
   age-keygen -o ~/.config/sops/age/keys.txt
   ```

3. **Fill in `config/.sops.yaml`** with your public key and the box's key (from
   the installer output or `mosaic status`).

4. **Create the secrets file:**
   ```bash
   cd deploy/onprem/config
   cp secrets.example.env secrets.env   # fill in real values (copy from the ECS task)
   sops encrypt -i secrets.env
   git add .sops.yaml secrets.env && git commit -m "On-prem secrets" && git push
   ```
   Also uncomment and fill the required non-secret values in `config/app.env`.

5. **Auth0**: add `https://<hostname>/callback` to Allowed Callback URLs and
   `https://<hostname>` to Allowed Logout URLs / Web Origins of the SPA app.
   (Not needed if the box takes over `portal.mosaicstreetministry.com`.)

6. **Move the data** from RDS:
   ```bash
   mysqldump -h <rds-host> -u <user> -p --single-transaction --set-gtid-purged=OFF \
     --routines --triggers mosaicoms | gzip > mosaic.sql.gz
   scp mosaic.sql.gz box:/tmp/ && ssh box sudo mosaic restore /tmp/mosaic.sql.gz
   ```
   `restore` strips RDS `DEFINER`/GTID lines, so the dump imports cleanly.

### Shipping code

Push to `main`. Actions builds `ghcr.io/milesressler/mosaic-oms:main`; the box
notices within ~5 minutes. Actions also rebuilds every Monday ~2am Austin time, so
Java/base-image security fixes ship without a code change. The box deploys
that like any release (about 20 seconds of downtime). **GitHub pauses scheduled
workflows after 60 days without repo activity.** If the repo goes quiet,
re-enable it under Actions → "Build on-prem image". Before switching it takes a DB backup, then waits up to 10
minutes for `/api/actuator/health` to report `UP`. If it never does, it rolls back
to the last good version and holds the bad one back until you push again.

Check what's deployed from anywhere: `https://<hostname>/api/actuator/info`
(git commit). With `DEPLOY_WEBHOOK_URL` set, every deploy, rollback, and failed
backup is posted to Slack.

### Changing config remotely

All remote configuration is **git**. Nothing listens for inbound connections.

| Change | How |
|---|---|
| Non-secret setting | Edit `config/app.env`, push |
| Secret / API key | `sops deploy/onprem/config/secrets.env` (opens decrypted in `$EDITOR`), push |
| Rotate who can decrypt | Edit `.sops.yaml`, `sops updatekeys config/secrets.env`, push |
| Emergency shell | `tailscale ssh <box>` (if installed) |

Any Spring property works. Write it in env-var form: `auth0.clientId` →
`AUTH0_CLIENTID`, `mosaic.oms.something-else` → `MOSAIC_OMS_SOMETHINGELSE`.

Box-only knobs live in `/etc/mosaic/box.env`: `APP_MEMORY_LIMIT` (default
`2g`) and `APP_HOST_PORT` (default `18080`, local-only).

Precedence, lowest to highest: `application.yml` → `config/app.env` →
`config/secrets.env` → box `/etc/mosaic/override.env`.

**Why it's safe in a public repo:** `secrets.env` values are encrypted to
specific age public keys; only your laptop and the box's `/etc/mosaic/age.key`
can decrypt them. Key *names* are visible, values are not. If you'd rather
not publish even ciphertext, move `config/` to a private repo and give the box a
read-only deploy key. The scripts only need `MOSAIC_SRC` to point at a
checkout containing `deploy/onprem/`.

**Trust boundary:** the box runs whatever is on `main` of this repo (scripts as
root, image as the app). Protect `main` with branch protection. That's the
same trust you already give the AWS pipeline.
