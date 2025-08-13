# ❓ FAQ

### What is Nebula Manager?
A fast CLI/TUI for running Slack Nebula: install/update Nebula, manage certs and firewall rules, validate configs, check connectivity, and schedule auto-updates.

---

### What platforms are supported?
Linux systems with `systemd` (Debian/Ubuntu and RHEL/Rocky/Alma are tested). It should work anywhere `bash`, `systemctl`, `jq`, and `yq` are available.

---

### Do I need to run it as root?
Yes for actions that touch `/etc/nebula`, install binaries, or control `systemd` services. Read-only tasks (like viewing status) may work without root.

---

### Where is the config for Nebula Manager itself?
Default: `/etc/nebula/nebula-manager.conf` (INI format).  
Override with: `nebula-manager --config=/path/to/nebula-manager.conf`.

---

### What does a minimal config look like?
```ini
[global]
bin_path=/usr/local/bin
cert_folder=certs
use_color=true
use_icons=true

[server.lighthouse]
dir=/etc/nebula/lighthouse
service=/etc/systemd/system/nebula-lighthouse.service
enabled=true
```

---

### Will it handle CA/host cert creation?
Yes—menus cover issuing new CA/host certs, listing, inspecting, expiry checks, and revocation. You can still use `nebula-cert` directly if you prefer.

---

### How are firewall rules managed?
From the TUI you can add/edit/delete inbound/outbound rules, adjust defaults (e.g., `outbound_action`), and tweak conntrack timeouts. Changes are validated before apply.

---

### What is the “Connectivity” check?
It pings peer nodes (from your server list) and builds a table of reachability and latency. You can optionally run `iperf3` bandwidth tests if `iperf3` is installed.

---

### Do I need `iperf3`?
No. It’s optional and only used when you choose bandwidth tests. Latency/reachability checks work with standard ping utilities.

---

### How do updates work?
- **Nebula updates**: It fetches official releases, validates them, and restarts safely.  
- **Rollback**: If a download or validation fails, it reverts automatically.  
- **Scheduling**: Add a cron entry or systemd timer to run `--auto-update-nebula`.

---

### Example cron for auto-update?
```bash
echo '0 3 * * * /usr/local/bin/nebula-manager --auto-update-nebula >> /var/log/nebula-manager.log 2>&1' | sudo tee /etc/cron.d/nebula-manager-update
```

---

### Where are logs?
- Your system’s journal (`journalctl -u <service>` for Nebula services).  
- Any cron-driven auto-update output goes to `/var/log/nebula-manager.log` if you use the example cron entry.

---

### What if `jq` or `yq` are missing?
The tool checks dependencies and will prompt you to install them. See the README “Dependencies” section for distro-specific commands.

---

### Can I keep my own directory layout?
Yes—point each server’s `dir` and `service` to your existing layout. The tool doesn’t force a schema beyond needing a `config.yml` and a valid systemd unit.

---

### Does it modify my Nebula binary?
Only when you ask it to update Nebula. Otherwise it leaves your install alone.

---

### Telemetry or network calls?
No telemetry. Network calls occur only for operations you invoke (e.g., checking releases, downloading binaries, or running connectivity tests).

---

### How do I uninstall Nebula Manager?
Remove the binary you installed:
```bash
sudo rm -f /usr/local/bin/nebula-manager
```
(Your Nebula configs, certs, and services remain untouched.)

---

### Can I pin Nebula to a specific version?
Yes. Just don’t run `--auto-update-nebula` (or set `ignore_nebula_update=true` in `nebula-manager.conf`) and install the exact Nebula version you want. You can also point updates to a tag URL when you do a manual install.

---

### Does this replace `nebula-cert` and editing `config.yml` by hand?
No—Nebula Manager wraps common tasks with safety checks and validation. You can still use `nebula-cert` and edit YAML manually whenever you prefer.

---

### Will it overwrite my existing `config.yml`?
No. Edits are applied intentionally and validated before any restart. If validation fails, nothing is applied. Keep a version control history for your `/etc/nebula` directory.

---

### Where should I store CA and host certificates?
A common pattern is:
```
/etc/nebula/<instance>/
└── certs/
    ├── ca.crt
    ├── host.crt
    └── host.key
```
You can set the `cert_folder` in `nebula-manager.conf` if you use a different layout.

---

### How do revocations work and where is the blocklist?
Revocations are recorded by fingerprint, and you can attach a human-readable reason. The blocklist lives alongside your certs so it’s portable with the rest of your configuration.

---

### Does it support multiple Nebula services on one host?
Yes. Add one `[server.<name>]` per instance in `nebula-manager.conf` (each with its own `dir` and systemd `service`). Only `enabled=true` entries show up for batch operations.

---

### How do I schedule safe, automatic Nebula updates?
Use cron or a systemd timer to call:
```bash
/usr/local/bin/nebula-manager --auto-update-nebula
```
If a download or validation fails, the script won’t replace your current Nebula binary.

---

### Can I use a proxy or run this behind a firewall?
Yes. Standard environment variables are respected by `curl/wget`:
```bash
export HTTPS_PROXY=http://proxy:3128
export NO_PROXY=127.0.0.1,localhost
```
For strict egress, allow GitHub release downloads and your distro repos for dependencies.

---

### Air-gapped hosts?
- Copy the Nebula tarball and `nebula-manager` script in via removable media.
- Set `ignore_nebula_update=true` so it doesn’t try online checks for Nebula.
- Set `disable_version_check=true` so it doesn't try online checks for Nebula Manager
- Install dependencies from your internal mirror or pre-load them.

---

### How do I verify what I’m installing?
Prefer tag URLs (e.g., `refs/tags/v1.0.0`) and verify checksums:
```bash
sha256sum nebula-manager.sh
```
You can also keep your own internal mirror and pin exact commit hashes.

---

### Will it work on non-systemd systems?
Nebula Manager targets `systemd`. On non-systemd distros, most read-only helpers still work, but service management features won’t.

---

### Which `yq` is required?
Nebula Manager works with **both**:
- **Debian/Ubuntu `yq` 3.x (jq-wrapper)** — e.g., `yq 3.1.0-3` (works fine)
- **Mike Farah `yq` v4+** — also supported

---

### Does the tool change firewall behavior on its own?
No. It only changes firewall rules when you explicitly add/edit/delete them in the TUI. Defaults and conntrack timeouts are adjusted only when you choose to change them.

---

### Can I run it inside a container?
Yes, if the container has access to the Nebula directories and (if needed) the host’s systemd via appropriate bind mounts or host-level commands. For full control of systemd services, run on the host.

---

### Can I customize colors or icons in the TUI?
Yes—toggle in `nebula-manager.conf`:
```ini
use_color=true
use_icons=true
```
Turn them off if your environment renders ANSI poorly.

---

### How do I report a bug?
Open a GitHub Issue with:
- Distro + version
- Nebula Manager version
- Exact steps/commands
- Relevant logs (redact secrets)
- Your `nebula-manager.conf` and service paths (if relevant)

---

### Can I contribute features?
Absolutely! Open an Issue to discuss the approach, then submit a PR. Please keep changes modular and include a brief description of testing steps.
