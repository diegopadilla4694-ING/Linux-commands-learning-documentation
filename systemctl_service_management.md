# Service Management Commands (`systemctl`).

---

# `systemctl` (System Control).
The main utility in modern Linux distributions to manage, start, stop, and inspect background services (daemons) and system units.

* **Basic Usage:** `systemctl <action> <service>`
* **Press the **`q`** key to exit paginated views (like `status` or `list-units`).

### `systemctl list-units --type=service`.
Displays a list of all active services currently loaded in the system's memory, filtering out other unit types like sockets or mounts.

* **Basic Usage:** `systemctl list-units --type=service`
* **Filter Only Running Services:** `systemctl list-units --type=service --state=running`
* **Filter Failed Services:** `systemctl list-units --type=service --state=failed`

### `systemctl status`.
Checks whether a specific service is currently active, failed, or disabled, and shows its most recent log entries.

* **Basic Usage:** `systemctl status <service>` (Example: `systemctl status ssh`)

---

## 2. Service Control & Startup.

`systemctl start` / `stop` / `restart` These commands let you turn a service on, shut it down, or reload its configuration immediately without rebooting.

* **Start a Service:** `sudo systemctl start <service>`
* **Stop a Service:** `sudo systemctl stop <service>`
* **Restart a Service:** `sudo systemctl restart <service>`
* **Enable at Boot & Start Now:** `sudo systemctl enable --now <service>`