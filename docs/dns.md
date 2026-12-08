# DNS at Cloudflare

Both `utoker.com` and `coldtrace.app` are registered at Porkbun but use
**Cloudflare's nameservers** (`kehlani.ns.cloudflare.com`, `lee.ns.cloudflare.com`).
Porkbun stays the registrar (billing, WHOIS, transfer lock); Cloudflare hosts the
authoritative DNS and, for the Pi-served hostnames, proxies traffic through its
edge.

## Records per zone

Records marked **orange** are proxied through Cloudflare (edge TLS, WAF, hides
origin IP). Records marked **grey** are DNS-only.

**utoker.com**

| Type  | Name              | Content                | Proxy   | TTL  |
|-------|-------------------|------------------------|---------|------|
| A     | utoker.com        | 76.76.21.21            | grey    | 600  |
| A     | airmon.utoker.com | Pi public IP (DDNS)    | orange  | auto |
| CNAME | www.utoker.com    | cname.vercel-dns.com   | grey    | 600  |
| CNAME | cloud.airmon.utoker.com | d3uh7rt73ve11j.cloudfront.net | grey | auto |
| CNAME | _573d...cloud.airmon.utoker.com | _88f8...acm-validations.aws | grey | auto |

**cloud.airmon.utoker.com (added 2026-12-07)**

The last two records belong to airmon's cloud replica, a read-only copy of
the dashboard on AWS (`docs/cloud-replica.md` and `infra/README.md` in the
airmon repo). The Pi does not serve this name and DDNS does not touch it.

- `cloud.airmon.utoker.com` points at the replica's CloudFront distribution.
- The `_573d...` record proves to AWS that the domain's owner asked for the
  hostname's certificate. **Do not delete it.** AWS checks it again at every
  renewal, and without it the certificate expires. Its full name and value
  come from `terraform output certificate_validation_records` in airmon's
  `infra/`.

Both must stay **grey**. Cloudflare's free certificate covers `utoker.com`
and `*.utoker.com`, which does not include a name two levels down, and
CloudFront serves its own certificate for the hostname. Proxied, the name
would fail TLS at Cloudflare's edge.

They were created through the API with the Pi's DDNS token
(`/etc/homelab/cloudflare.env`), with `curl` run on the Pi so the token never
left it. The command is in airmon's `infra/README.md`.

**airmon.utoker.com failover (added 2026-12-08)**

A Cloudflare Worker, `airmon-failover`, runs on the route
`airmon.utoker.com/*`. It passes each request to the Pi and, when the Pi
does not answer, returns the cloud replica's answer for the same path. Its
code, limits and deploy script are in the airmon repo (`worker/README.md`).

- The `airmon.utoker.com` record must stay **orange**. A Worker route only
  sees proxied traffic.
- The route is set to fail open: past the free plan's 100,000 Worker
  requests a day, requests go to the Pi as if the Worker were not there.
- It is deployed with the Pi's token (below), by `worker/deploy.sh` in the
  airmon repo, which makes its API calls on the Pi over SSH.
- Devices that use the Pi's own DNS (the home LAN) never pass through it:
  they resolve the name to the Pi's LAN address (`docs/dns-lan.md`) and get
  no failover.
- `scripts/healthcheck.sh` does not accept the replica's answer as proof
  that the Pi is reachable (`docs/monitoring.md`).

**utoker.com mail (iCloud+ Custom Email Domain, added 2026-11-12)**

Mail for utoker.com is hosted by iCloud Mail. iCloud is the only service that
sends as @utoker.com.

| Type  | Name                       | Content                                       | Proxy | TTL  |
|-------|----------------------------|-----------------------------------------------|-------|------|
| MX 10 | utoker.com                 | mx01.mail.icloud.com                          | —     | 3600 |
| MX 10 | utoker.com                 | mx02.mail.icloud.com                          | —     | 3600 |
| TXT   | utoker.com                 | `v=spf1 include:icloud.com ~all`              | —     | 3600 |
| TXT   | utoker.com                 | `apple-domain=FBkrmrylUeXNf328` (ownership)   | —     | 3600 |
| CNAME | sig1._domainkey.utoker.com | sig1.dkim.utoker.com.at.icloudmailadmin.com   | grey  | 3600 |
| TXT   | _dmarc.utoker.com          | `v=DMARC1; p=quarantine; adkim=r; aspf=r`     | —     | 3600 |

If another service ever sends as @utoker.com (a contact form, newsletter or
transactional mail), first add it to the SPF `include:`s and set up its DKIM
with a utoker.com selector. The `p=quarantine` DMARC policy sends unaligned
mail to spam. Do not create a second SPF record: merge the new include into
the existing one.

**coldtrace.app**

| Type  | Name              | Content                                | Proxy   | TTL  |
|-------|-------------------|----------------------------------------|---------|------|
| A     | coldtrace.app     | 216.198.79.1                           | grey    | 600  |
| CNAME | *.coldtrace.app   | 317302a78fda56d9.vercel-dns-017.com    | grey    | 600  |

ColdTrace was archived on 2026-11-09 and `api.coldtrace.app` no longer has a
record of its own, so that name falls through to the wildcard. Keep the
wildcard: `www.coldtrace.app` depends on it. `coldtrace.app` and `www` serve a
static "archived" page from the Vercel project `coldtrace-archived`. Auto-renew
is off at Porkbun, so the domain lapses on 2027-09-24.

The two apex A records and both Vercel-target records stay **grey** — Vercel
handles its own edge and proxying through Cloudflare would break its cert
provisioning.

## Zone-level settings

- **SSL/TLS mode**: Full (strict). Cloudflare validates the origin's Let's
  Encrypt cert. Anything less either breaks TLS or is insecure.
- **Always Use HTTPS**: on.

## DDNS

Residential IP can rotate. `homelab-ddns.timer` runs
[scripts/update-ddns.sh](../scripts/update-ddns.sh) every 5 minutes to keep the
proxied A record (`airmon.utoker.com`) aligned with the Pi's current public IP
via Cloudflare's REST API.

The record content is the *origin* IP; Cloudflare terminates the client
connection at its edge and forwards to that IP. Clients never see the origin IP
directly.

### One-time setup

1. **Create a Cloudflare API token** at
   [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens).
   Use "Create Custom Token" with least-privilege permissions:

   | Category | Permission | Level |
   |----------|------------|-------|
   | Zone | DNS | Edit |

   **Zone Resources**: Include → Specific zone → `utoker.com`. Do NOT use
   "All zones" — the DDNS process should only be able to touch this zone.

   **Client IP filter**: leave it empty. The Pi reaches Cloudflare over IPv6,
   not over the home IPv4 address, and the home address changes, which is
   the reason DDNS exists. With a filter set, every DDNS run failed with a
   401 on 2026-07-20.

   The token in use has since been given more than this table: among others,
   `Account / Workers Scripts / Edit` and `Zone / Workers Routes / Edit`
   (2026-12-08), which the failover Worker's deploy needs. To change its
   permissions, use **Edit** on the token, never **Roll**: Edit keeps the
   token's value, Roll replaces it and DDNS stops until the Pi has the new
   one.

2. **Look up the zone and record IDs** so the script knows what to update.
   Any machine with the token works; example uses the Pi:

   ```bash
   TOKEN=<paste the token>
   for d in utoker.com; do
     ZID=$(curl -sH "Authorization: Bearer $TOKEN" \
       "https://api.cloudflare.com/client/v4/zones?name=$d" \
       | jq -r '.result[0].id')
     echo "$d zone_id=$ZID"
     curl -sH "Authorization: Bearer $TOKEN" \
       "https://api.cloudflare.com/client/v4/zones/$ZID/dns_records?type=A" \
       | jq -r '.result[] | select(.proxied) | "  \(.name) record_id=\(.id)"'
   done
   ```

3. **Store the token and IDs on the Pi**, `mode 0600`, owner `root`:

   ```bash
   sudo mkdir -p /etc/homelab
   sudo tee /etc/homelab/cloudflare.env >/dev/null <<'EOF'
   CF_API_TOKEN=paste_token_here
   CF_ZONE_ID_UTOKER=paste_utoker_zone_id_here
   CF_RECORD_ID_AIRMON=paste_airmon_record_id_here
   EOF
   sudo chmod 600 /etc/homelab/cloudflare.env
   sudo chown root:root /etc/homelab/cloudflare.env
   ```

4. **Enable the timer:**

   ```bash
   sudo systemctl enable --now homelab-ddns.timer
   ```

5. **Verify:** run once by hand, watch the journal.

   ```bash
   sudo systemctl start homelab-ddns.service
   journalctl -u homelab-ddns.service -n 20 --no-pager
   ```

   First run should say `airmon.utoker.com: already <ip>` (or update it). Repeated
   runs are silent on stable IP.

The key file is NOT in git and never leaves the Pi. If the Pi is rebuilt,
recreate it from your password manager.

## Nameserver history

- 2026-07-15: nameservers migrated from Porkbun (`*.ns.porkbun.com`) to Cloudflare
  (`kehlani.ns.cloudflare.com`, `lee.ns.cloudflare.com`) for both domains, to put
  Cloudflare's edge in front of the Pi-served hostnames. Porkbun remains the
  registrar.
