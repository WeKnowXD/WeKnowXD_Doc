# Monitoring Setup (Prometheus + Grafana)

This document describes how the WeKnowXD monitoring stack is set up, so every group member can reproduce it, maintain it, and debug it.

**What we get:** live dashboards (requests per second, response times, errors per endpoint) for the Go application, shown in Grafana.

---

## 1. Architecture

Two separate AWS servers (on two different AWS accounts, same region `eu-north-1`):

```
 Server A (application)                         Server B (monitoring)
┌──────────────────────────────┐              ┌───────────────────────────────┐
│ Go app (Docker)   :8080      │              │ Prometheus (Docker)  :9090    │
│ /metrics endpoint :2112  ◄───┼── scrapes ───┼── (every 15 s)                │
│                              │   over HTTP  │        ▲                      │
└──────────────────────────────┘              │        │ queries              │
                                              │ Grafana (Docker)     :3000    │
                                              └───────────────────────────────┘
                                                          ▲
                                                 Browser / team members
```

| Component | Runs on | Role |
|---|---|---|
| Go app | Server A | Exposes metrics at `/metrics` on port **2112** |
| Prometheus | Server B | Pulls ("scrapes") metrics from server A every 15 seconds and stores them |
| Grafana | Server B | Reads from Prometheus and draws dashboards |

**Key idea:** Prometheus *pulls* data. The application never sends anything. This is why server A must allow incoming connections from server B on port 2112, and why server B only needs server A's IP in one file (`prometheus.yml`).

### Values used in our setup

| Item | Value |
|---|---|
| Server A public IP | `13.51.160.143` |
| Server B public IP (Elastic IP) | `13.48.17.228` |
| Region | `eu-north-1` (Stockholm) |
| Linux user on both servers | `ubuntu` |
| Metrics port (server A) | `2112` |
| Grafana port (server B) | `3000` |
| Prometheus port (server B) | `9090` (localhost only) |

---

## 2. Create server B (EC2)

1. In the AWS console, select the same region as server A (`eu-north-1`).
2. Go to **EC2 → Launch instance** and use:

| Field | Value |
|---|---|
| Name | `weknowxd-monitoring` |
| AMI | Ubuntu Server 24.04 LTS |
| Instance type | `t3.small` (2 GB RAM). `t3.micro` (1 GB) works but is tight |
| Storage | 20-30 GB gp3 |
| Key pair | RSA (or ED25519), `.pem` format. Download it once and keep it safe, never commit it to Git |
| Security group | Create new (AWS names it `launch-wizard-N`). Allow **SSH (22)** from your IP |

3. **Allocate an Elastic IP** (EC2 → Elastic IPs → Allocate → Associate with the instance). Without it, the public IP changes every time the server is stopped and started, and everything that refers to the IP breaks.
4. Set a **budget alarm** (Billing → Budgets) so credits are not used up unnoticed. Note that public IPv4 addresses are billed.

> **Common mistake:** AWS also has a security group called `default`. Rules added there do nothing unless the group is attached to the instance. Always edit the group shown under **EC2 → your instance → Security tab**.

---

## 3. SSH access for the whole group

### 3.1 Add each member's public key on server B

Each member sends the content of their **public** key (`~/.ssh/id_rsa.pub`, one line starting with `ssh-rsa ...`). Never share the private key.

Log in once as the creator of the server and run, once per person:

```bash
echo "ssh-rsa AAAA... name@computer" >> ~/.ssh/authorized_keys
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

`>>` appends a new line, so existing keys are kept.

### 3.2 Open port 22 in the security group

In the server's security group, edit the **SSH (22)** inbound rule and add each member's IP as `x.x.x.x/32` (find it at https://checkip.amazonaws.com). Alternatively use `0.0.0.0/0`, which is more convenient but exposes SSH to the whole internet (key login only).

### 3.3 One-command login with an SSH alias

Every member adds this to their **own** `~/.ssh/config` (Windows: `C:\Users\<name>\.ssh\config`):

```
Host aws-monitor
    HostName ec2-13-48-17-228.eu-north-1.compute.amazonaws.com
    User ubuntu
```

After that, anyone logs in with:

```bash
ssh aws-monitor
```

If a member uses a non-default key, add `IdentityFile ~/.ssh/<keyname>` to the block.

---

## 4. Install Docker on server B

```bash
sudo apt update
sudo apt install -y docker.io docker-compose-v2
sudo usermod -aG docker ubuntu
```

Log out and back in (group membership is read at login), then verify:

```bash
docker --version
docker compose version
groups            # should include "docker"
```

`usermod -aG docker ubuntu` adds the user `ubuntu` to the `docker` group (`-a` = append, `-G` = group), so Docker commands work without `sudo`. Members of this group effectively have root-level access to the machine.

---

## 5. Server A: expose metrics and allow server B in

### 5.1 Add metrics to the Go application

Install the libraries:

```bash
go get github.com/prometheus/client_golang/prometheus/promhttp@latest
go get github.com/prometheus/client_golang/prometheus/promauto@latest
```

Create `internal/metrics/metrics.go`:

```go
// Package metrics exposes Prometheus metrics for the server.
package metrics

import (
	"net/http"
	"time"

	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promauto"
)

var (
	requests = promauto.NewCounterVec(prometheus.CounterOpts{
		Name: "http_requests_total",
		Help: "Number of HTTP requests",
	}, []string{"method", "path", "status"})

	duration = promauto.NewHistogramVec(prometheus.HistogramOpts{
		Name:    "http_request_duration_seconds",
		Help:    "Response time per request",
		Buckets: prometheus.DefBuckets,
	}, []string{"method", "path"})
)

type statusRecorder struct {
	http.ResponseWriter
	status int
}

func (s *statusRecorder) WriteHeader(code int) {
	s.status = code
	s.ResponseWriter.WriteHeader(code)
}

// Middleware measures request count and response time for every request.
func Middleware(next http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		start := time.Now()
		rec := &statusRecorder{ResponseWriter: w, status: http.StatusOK}
		next.ServeHTTP(rec, r)

		path := r.Pattern // e.g. "GET /api/search", set by the mux after routing
		if path == "" {
			path = "unmatched" // avoids thousands of unique label values
		}
		requests.WithLabelValues(r.Method, path, http.StatusText(rec.status)).Inc()
		duration.WithLabelValues(r.Method, path).Observe(time.Since(start).Seconds())
	})
}
```

Update `main.go` (existing imports stay, add the two new ones):

```go
import (
	// ... existing imports, plus:
	"github.com/WeKnowXD/WeKnowXD_Project/internal/metrics"
	"github.com/prometheus/client_golang/prometheus/promhttp"
)

func main() {
	config.Load()
	logging.Init(config.LogPath())
	auth.Init()
	database.Init(config.DSN())

	// Separate metrics server on its own port (only for Prometheus)
	go func() {
		m := http.NewServeMux()
		m.Handle("/metrics", promhttp.Handler())
		log.Fatal(http.ListenAndServe(":2112", m))
	}()

	mux := http.NewServeMux()
	apphttp.Router(mux)
	if err := http.ListenAndServe(config.Addr(), metrics.Middleware(mux)); err != nil {
		log.Fatal(err)
	}
}
```

Notes:
- `r.Pattern` requires Go 1.23 or newer.
- Metrics run on a **separate port (2112)** so that the security group can restrict them to server B only. The public app on port 8080 does not expose `/metrics`.
- The `Dockerfile` must copy the `internal/` folder into the build, and the build must be redeployed after the change.

### 5.2 Publish the port in Docker

In the `docker-compose.yml` on server A:

```yaml
ports:
  - "8080:8080"
  - "2112:2112"
```

Test on server A itself:

```bash
curl localhost:2112/metrics
```

You should see many lines starting with `# HELP`.

### 5.3 Allow server B in server A's security group

On server A's AWS account, add an inbound rule to the security group **attached to the instance**:

| Type | Protocol | Port | Source |
|---|---|---|---|
| Custom TCP | TCP | 2112 | `13.48.17.228/32` (server B) |

The Source must be exactly one address ending in `/32`.
- `0.0.0.0/0` means the whole internet (works, but exposes metrics to everyone).
- `0.0.0.0/32` matches nothing useful.

Because the servers are on different AWS accounts, the owner of server A's account must create this rule.

---

## 6. The two configuration files on server B

Create a folder, e.g. `~/monitor`, with these three files.

### 6.1 `prometheus.yml`

```yaml
global:
  scrape_interval: 15s
scrape_configs:
  - job_name: weknowxd-app
    static_configs:
      - targets: ["13.51.160.143:2112"]
```

| Line | Meaning |
|---|---|
| `scrape_interval: 15s` | Prometheus fetches new data every 15 seconds |
| `job_name` | A label that groups the targets. It appears on every metric as `job="weknowxd-app"` |
| `targets` | `IP:port` of what to scrape. Prometheus calls `http://<target>/metrics` automatically |

This is the **only** place server A's IP is configured on server B. To monitor more servers, add more addresses to `targets`.

### 6.2 `docker-compose.yml`

```yaml
services:
  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro
      - prometheus_data:/prometheus
    ports:
      - "127.0.0.1:9090:9090"
    restart: unless-stopped

  grafana:
    image: grafana/grafana
    environment:
      - GF_SERVER_ROOT_URL=https://weknowxd.wtf/grafana/
      - GF_SERVER_SERVE_FROM_SUB_PATH=true
      - GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_ADMIN_PASSWORD}
    volumes:
      - grafana_data:/var/lib/grafana
    ports:
      - "3000:3000"
    restart: unless-stopped

volumes:
  prometheus_data:
  grafana_data:
```

| Setting | Meaning |
|---|---|
| `./prometheus.yml:/etc/prometheus/prometheus.yml:ro` | Mounts our config into the container, read-only |
| `prometheus_data` / `grafana_data` | Named volumes: data survives container restarts and re-creation |
| `127.0.0.1:9090:9090` | Prometheus is reachable **only from the server itself**, not from the internet |
| `3000:3000` | Grafana is reachable from outside (restricted by the security group) |
| `GF_SERVER_ROOT_URL` | The public URL Grafana will be served from (`weknowxd.wtf/grafana/`) |
| `GF_SERVER_SERVE_FROM_SUB_PATH=true` | Makes Grafana serve under `/grafana/` instead of `/` |
| `GF_SECURITY_ADMIN_PASSWORD=${GRAFANA_ADMIN_PASSWORD}` | Admin password, read from the `.env` file |
| `restart: unless-stopped` | Containers start again after a reboot or crash |

### 6.3 `.env`

```
GRAFANA_ADMIN_PASSWORD=choose-a-long-and-strong-password
```

- Docker Compose reads this file automatically when it sits next to `docker-compose.yml`.
- **Never commit `.env` to Git.** Add it to `.gitignore`.
- The password only takes effect the first time Grafana starts with an empty `grafana_data` volume. To change it later:
  ```bash
  docker compose exec grafana grafana cli admin reset-admin-password "new-password"
  ```

### 6.4 Start the stack

```bash
cd ~/monitor
docker compose up -d
docker ps          # both containers should show "Up"
```

---

## 7. Open Grafana's port (server B security group)

In the security group attached to server B (EC2 → instance → **Security** tab):

| Type | Port | Source |
|---|---|---|
| Custom TCP | 3000 | Your own IP (`My IP`), or the member's IP |

Port **9090 stays closed** (Prometheus is bound to localhost).

Open Grafana at:

```
http://13.48.17.228:3000/grafana/
```

- Use `http://` (there is no certificate yet).
- The `/grafana/` at the end is required because of `SERVE_FROM_SUB_PATH`.
- Because `GF_SERVER_ROOT_URL` points at `weknowxd.wtf`, Grafana can redirect to that domain after login before the proxy exists. As a workaround use an SSH tunnel: `ssh -L 3000:localhost:3000 aws-monitor`, then open `http://localhost:3000/grafana/`.

---

## 8. Configure Grafana

### 8.1 Log in
- Username: `admin`
- Password: the value of `GRAFANA_ADMIN_PASSWORD`

### 8.2 Add Prometheus as a data source
**Connections → Data sources → Add data source → Prometheus**
- URL: `http://prometheus:9090`
- Click **Save & test** (it should report success)

`prometheus` works as a hostname because both containers share the same Docker network, and Docker uses the service name from the compose file as the hostname.

### 8.3 Create a dashboard
**Dashboards → New → New dashboard → Add visualization**, choose Prometheus, and try:

| Panel | PromQL query |
|---|---|
| Requests per second | `sum(rate(http_requests_total[1m]))` |
| Requests per endpoint | `sum by (path) (rate(http_requests_total[1m]))` |
| 95th percentile response time | `histogram_quantile(0.95, sum by (le) (rate(http_request_duration_seconds_bucket[5m])))` |
| Server errors | `sum(rate(http_requests_total{status=~"Internal Server Error\|Bad Gateway"}[5m]))` |

Generate some traffic on the app, otherwise the graphs are empty.

> Tip: the `status` label contains text such as `OK` (from `http.StatusText`). Using the numeric code (`strconv.Itoa(rec.status)`) instead would allow the simpler query `status=~"5.."`.

### 8.4 Add users for the group
**Administration → Users and access → Users → New user**. Roles: **Viewer** (read only), **Editor** (can change dashboards), **Admin**.

---

## 9. Verification checklist

Run from server B unless stated otherwise.

| # | Check | Command / action | Expected |
|---|---|---|---|
| 1 | Containers running | `docker ps` | `prometheus` and `grafana` are `Up` |
| 2 | App exposes metrics (on server A) | `curl localhost:2112/metrics` | Text with `# HELP` |
| 3 | B can reach A | `curl -m 5 http://13.51.160.143:2112/metrics` | Same text as above |
| 4 | Prometheus scrapes A | `curl -s localhost:9090/api/v1/targets \| grep -o '"health":"[a-z]*"'` | `"health":"up"` |
| 5 | Grafana reaches Prometheus | Data source → Save & test | Green success message |
| 6 | Data in Grafana | Explore → `http_requests_total` | Series appear |

---

## 10. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Browser: `ERR_CONNECTION_TIMED_OUT` on port 3000 | Security group rule missing, on the wrong group, or your IP changed | Add the rule to the group shown under the instance's **Security** tab. Compare your IP with https://checkip.amazonaws.com |
| `curl` to server A hangs / times out (check 3) | Server A's security group does not allow `13.48.17.228/32` on port 2112 | Add the inbound rule (section 5.3). Remember it is on another AWS account |
| `curl` to server A: `connection refused` | App not rebuilt with the metrics code, or port 2112 is not published in Docker | Redeploy, check `ports:` in compose, test `curl localhost:2112/metrics` on server A |
| Prometheus target shows `down` with `lastError` | Same as the two rows above | Read the full error: `curl -s localhost:9090/api/v1/targets \| grep -o '"lastError":"[^"]*"'` |
| Grafana data source test succeeds but dashboards are empty | Prometheus has no data because the scrape target is down | Fix the target first (see above) |
| Cannot log in to Grafana | Password from `.env` was not applied (volume already existed) | Reset with `grafana cli admin reset-admin-password` (see 6.3) |
| `ufw` blocks traffic | Ubuntu firewall active | `sudo ufw status`. It is inactive on our servers by default |
| `permission denied` running `docker` | User not in `docker` group or no re-login | `sudo usermod -aG docker ubuntu`, log out and in |
| SSH: `Permission denied (publickey)` | Public key missing in `authorized_keys` or wrong file permissions | Check section 3.1 and `chmod 700 ~/.ssh; chmod 600 ~/.ssh/authorized_keys` |
| SSH hangs | Port 22 not open for your IP | Update the SSH rule in the security group |

---

## 11. The essentials to understand

1. **Pull, not push.** Prometheus fetches `/metrics` from the app. Therefore the firewall on the *app* server (A) must allow the monitoring server (B), not the other way round.
2. **A timeout is a firewall problem, "connection refused" is a "nothing is listening" problem.** This distinction solves most connectivity issues quickly.
3. **Security groups are the firewall.** Always edit the group attached to the instance. Rules in the wrong group do nothing. A source of `x.x.x.x/32` means exactly one IP.
4. **Least exposure.** Metrics are on a separate port that only server B may reach. Prometheus is bound to `127.0.0.1`. Grafana's port is limited to known IPs.
5. **Elastic IPs keep addresses stable.** Prometheus and the SSH alias both rely on fixed IPs.
6. **Containers are disposable, volumes are not.** Dashboards and metric history live in the named volumes `grafana_data` and `prometheus_data`. `docker compose down` keeps them, but `docker compose down -v` deletes them.
7. **Secrets stay out of Git.** `.env`, `.pem` files and private SSH keys must never be committed.
8. **Metric labels must stay low-cardinality.** We label by route pattern (`GET /api/search`), not by raw URL, otherwise Prometheus would store a new series for every unique URL.

---

## 12. Planned next step: `weknowxd.wtf/grafana/`

To serve Grafana under our own domain, a reverse proxy on the server that hosts `weknowxd.wtf` (server A) forwards `/grafana/` to server B:

```nginx
location /grafana/ {
    proxy_pass http://13.48.17.228:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Real-IP $remote_addr;
}
```

Requirements:
- `proxy_pass` must **not** end with a path, because Grafana already expects `/grafana/` (set by `SERVE_FROM_SUB_PATH`).
- Server B's security group must then allow port **3000 from server A's IP** (`13.51.160.143/32`), and can be closed for everyone else.
- This requires that the domain's web traffic goes through nginx (or Caddy) on server A. Check what currently serves `weknowxd.wtf` before implementing.
