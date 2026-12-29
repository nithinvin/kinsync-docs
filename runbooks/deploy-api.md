# Runbook: Deploy kinsync-api (first install, update, rollback)

**Last verified:** 2026-12-28 — section B run on the VM: `8548b3d` → `f64dbc5`, without a migration;
working tree clean; `/health/db` ok after the restart. The run on 2026-12-27 included the first
migration (`0001`) after a manual backup.

## Purpose / When to use
- **A.** First install on a fresh VM (after [vm-provisioning-and-hardening.md](vm-provisioning-and-hardening.md)).
- **B.** Deploying a new version from `main` (or a tag).
- **C.** Rolling back to the previous known-good tag.
- **D.** Installing or replacing the Firebase key for push notifications.

## Prerequisites
- SSH access as `<admin-user>` (sudo).
- The change is merged/pushed to GitHub and `qa_tools/check_sanity.sh` passed locally.
- Note the currently deployed commit before changing anything (Step B1).

## A. First install
```bash
sudo apt install -y python3-venv python3-pip git
sudo mkdir -p /opt/kinsync-api && sudo chown kinsync:kinsync /opt/kinsync-api
sudo -u kinsync -H bash                 # not `sudo -i`: the account has no login shell
git clone https://github.com/nithinvin/kinsync-api.git /opt/kinsync-api
cd /opt/kinsync-api
python3 -m venv .venv
.venv/bin/pip install --upgrade pip
.venv/bin/pip install -r requirements.txt
cp .env.example .env && chmod 600 .env
# edit .env: DATABASE_URL=postgresql+asyncpg://kinsync:<password>@localhost:5432/kinsync
.venv/bin/alembic upgrade head           # creates the tables
exit
sudo cp /opt/kinsync-api/deploy/kinsync-api.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now kinsync-api.service
```
Then [caddy-and-tls.md](caddy-and-tls.md) and the **Verify** section below.

## B. Deploy an update
```bash
ssh <admin-user>@kinsync.ddns.net
sudo -u kinsync -H bash                 # not `sudo -i`: the account has no login shell
cd /opt/kinsync-api
git log -1 --oneline                     # B1: record current commit (rollback target)
git fetch --tags
git status --short                       # must be empty — no hand edits on the VM
git checkout main && git pull --ff-only  # or: git checkout review-N
.venv/bin/pip install -r requirements.txt
.venv/bin/alembic upgrade head           # back up the DB first — see postgres runbook, section C
exit
sudo systemctl restart kinsync-api.service
```
If `deploy/kinsync-api.service` changed in this release:
```bash
sudo cp /opt/kinsync-api/deploy/kinsync-api.service /etc/systemd/system/
sudo systemctl daemon-reload && sudo systemctl restart kinsync-api.service
```

## Verify
```bash
systemctl is-active kinsync-api.service           # active
journalctl -u kinsync-api.service -n 30 --no-pager  # no tracebacks
curl -s https://kinsync.ddns.net/health            # {"status":"ok"}
curl -s https://kinsync.ddns.net/health/db         # {"status":"ok"}
```
Record the deployed SHA in the phase file's commit log ([../plan/](../plan/)).

## C. Rollback
```bash
sudo -u kinsync -H bash                 # not `sudo -i`: the account has no login shell
cd /opt/kinsync-api
git checkout <previous-sha-or-tag>       # e.g. review-2
.venv/bin/pip install -r requirements.txt
# If a migration ran: `.venv/bin/alembic downgrade <rev>` BEFORE the checkout above (the old version
# does not have the newer migration files), or restore the pre-deploy backup. Downgrading below
# 0001 deletes all profiles and pairings.
exit
sudo systemctl restart kinsync-api.service
```
Then run **Verify**.

## D. Firebase key for push notifications
*Not yet run on the VM (written 2026-12-29).* Needs an api version with P7. The key lets anyone send
pushes in the name of KinSync: never put it in git, chat or email.

1. Firebase console → Project settings → Service accounts → **Generate new private key**.
2. On your computer, copy it to your home directory on the VM and delete the download:
   ```bash
   scp <downloaded-key>.json <admin-user>@kinsync.ddns.net:fcm-key.json
   rm <downloaded-key>.json
   ```
3. On the VM, as `<admin-user>`:
   ```bash
   chmod 600 ~/fcm-key.json
   sudo install -o kinsync -g kinsync -m 600 ~/fcm-key.json /opt/kinsync-api/fcm-service-account.json
   rm ~/fcm-key.json
   sudo -u kinsync -H nano /opt/kinsync-api/.env
   # add: FCM_CREDENTIALS_FILE=/opt/kinsync-api/fcm-service-account.json
   sudo systemctl restart kinsync-api.service
   sudo -u kinsync -H git -C /opt/kinsync-api status --short   # must stay empty (the file is ignored)
   ```
4. Run **Verify**. The log must not contain `FCM_CREDENTIALS_FILE is not set`.

To replace a key, repeat the steps and then delete the old key in the Google Cloud console
(IAM → Service accounts → Keys). New alerts are created only 15 minutes after each service start.

## Troubleshooting
- `This account is currently not available.`: `kinsync` is a service account without a login shell
  (seen on the VM on 2026-12-25), so `sudo -i` and `su -` fail. Use `sudo -u kinsync -H <command>`.
  Do not give the account a login shell again.
- `fatal: detected dubious ownership` when running git as your admin user: the checkout belongs
  to `kinsync`. Run git as `kinsync` (`sudo -u kinsync -H git -C /opt/kinsync-api ...`), or for a read-only peek:
  `git -c safe.directory=/opt/kinsync-api -C /opt/kinsync-api log -1 --oneline`.
- Service fails to start → `journalctl -u kinsync-api.service -n 100`. A `ValidationError` from
  pydantic means `.env` is missing a required value (`DATABASE_URL`).
- `PushConfigurationError` or a `ValidationError` for `fcm_credentials_file` at the start: the key file
  is missing, unreadable for `kinsync` or not a service-account key. Repeat section D, or remove
  `FCM_CREDENTIALS_FILE` from `.env` to run without pushes.
- `Push of alert ... failed ... RefreshError` in the log: Google refuses the key (deleted key or wrong
  clock on the VM).
- `/health/db` 503 → [health-check-failures.md](health-check-failures.md).
- `PermissionError` on `~/.postgresql/...` under systemd → `ProtectHome=true` interaction; fixed
  in api `e5f0ca1` by disabling client SSL for loopback. Don't remove that without re-testing.
