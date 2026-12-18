# Service Level Agreement – WeKnowXD

**Service:** WeKnowXD search engine – https://weknowxd.wtf  
**Provider:** The WeKnowXD group  
**Effective from:** December 2026  
**Review:** This SLA is reviewed at the end of each semester or after any major incident.  

---

## 1. Service Scope

### Covered services
| Feature | Endpoints |
|---|---|
| Search (web + API) | `/`, `/search`, `/api/search` |
| User accounts | `/register`, `/login`, `/api/register`, `/api/login`, `/api/logout` |
| Weather | `/weather`, `/api/weather` |
| Supporting API | `/api/active-users` |

All API endpoints follow the course's OpenAPI specification.

### Not covered
- Outages caused by our cloud provider, DNS provider or Let's Encrypt.
- Downtime caused by misuse of the service (e.g. abusive traffic or attacks we could not reasonably prevent).
- Accuracy or completeness of search results.

---

## 2. Performance Metrics

| Metric | Commitment | How it is measured |
|---|---|---|
| **Availability** | The site is down for **no more than 3 days in total per month** ca. 90 % uptime | External uptime monitor checking `https://weknowxd.wtf/` at a fixed interval |
| **Deployment safety** | Every deployment is verified by automated smoke tests | GitHub Actions: checks that all containers run and key endpoints return `200` |

This matches our response times: even a critical outage should be fixed within 3 days (see section 3).

The service counts as available when it responds with a successful status code. Downtime is counted from the first failed check until the service responds again. The monitor runs outside our own server, so it still detects outages when the server itself is down.

---

## 3. Response and Resolution

WeKnowXD is maintained without on-call duty or fixed working hours. Support is therefore **best effort**, and the times below are maximums, not typical response times. Times are counted from when the incident is reported.

| Severity | Example | First response | Target resolution |
|---|---|---|---|
| **Critical** | Site is down, or login/search fails for all users | Within 24 hours | Within 3 days |
| **High** | Major feature broken or severely slow, but site is up | Within 2 days | Within 1 week |
| **Low** | Minor bug, cosmetic issue, question | Within 1 week | Next planned release |

First response means a group member has acknowledged the incident and taken ownership of it, not that it is fixed.

**Incident process**
1. Incident is detected (failed smoke test, a drop in search activity, or a user report via GitHub Issues) and the group is alerted.
2. A group member acknowledges it, assesses severity and creates an issue with an issue-branch.
3. Fix is merged through our normal Git flow and deployed. THe smoke tests confirm recovery.
4. For Critical incidents, a short postmortem is written and released.

If needed, a previous release can be restored by redeploying an earlier tagged image.

---

## 4. Security Measures

- **Encrypted traffic:** All traffic is served over HTTPS with automatically renewed Let's Encrypt certificates (nginx-proxy + acme-companion).
- **Sessions:** Session tokens are cryptographically random and stored in `HttpOnly`, `Secure`, `SameSite=Lax` cookies that expire after 24 hours.
- **Database:** PostgreSQL is only reachable inside the Docker network, and queries are parameterized to prevent SQL injection.
- **Secrets:** Credentials and SSH keys are kept in `.env` files and GitHub Secrets – never in the repository.
- **Code quality:** Linting and automated checks run in CI before code reaches `main`.
- **Passwords:** Passwords are never stored in plain text. Known limitation: the hashing algorithm (MD5) is inherited from the legacy system and is not considered secure.

---

## 5. Compliance Standards

- **GDPR:** We store username, email address and a password hash, nothing more than needed to provide an account.
- Data is only used to operate the service and is never sold or shared with third parties.
- Users can request deletion of their account and data by creating an issue or contacting the group; requests are handled within **30 days**.
- Search requests may be logged for monitoring and improving the service. Logs are used in aggregate and are not used to profile individual users.

