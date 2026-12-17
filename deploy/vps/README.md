# VPS-Hosting (Produktion seit 2026-12-16)

Die Produktion läuft nicht mehr auf Cloudflare Workers, sondern auf einem eigenen VPS mit Caddy und einem
Node-Origin unter systemd. Cloudflare Workers/Pages/R2 dieses Kontos wurden am 2026-12-16 gelöscht; der
Cloudflare-Deploy-Workflow ist deaktiviert (siehe `.github/workflows/deploy.yml`). GitHub bleibt die Quelle der Wahrheit.

## Aufbau auf dem VPS

- Repo-Checkout: `/srv/proud-de/repo` (das committete `site/` ist der Docroot).
- PDFs: `data/input/pdfs/` aus Git LFS (`git lfs pull`), ersetzt den früheren R2-Bucket `proud-preview-pdfs`.
- Origin: `node src/serve.mjs` auf `127.0.0.1:8787` (statischer Export, Search-API, MCP unter `/mcp`,
  PDFs unter `/assets/pdfs/`).
- TLS + Reverse-Proxy: Caddy, Site-Block in `Caddyfile.snippet`.
- Dienst: `proud-de.service` unter `/etc/systemd/system/proud-de.service`.

## Deploy / Update

```sh
cd /srv/proud-de/repo
git pull --ff-only
git lfs pull                 # Magazin-PDFs (~3,3 GB) aus Git LFS
npm ci --no-audit --no-fund
npm run build:site           # statischen Export neu erzeugen, falls sich Inhalte ändern
sudo systemctl restart proud-de
```

## Erstinstallation

```sh
sudo cp deploy/vps/proud-de.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now proud-de
# deploy/vps/Caddyfile.snippet an /etc/caddy/Caddyfile anhängen, dann:
sudo caddy validate --config /etc/caddy/Caddyfile && sudo systemctl reload caddy
sudo ufw allow 80/tcp && sudo ufw allow 443/tcp
```

DNS: `proud.xn--wp9h.tk` ist ein CNAME auf den VPS-Hostnamen, **DNS only** (graue Wolke), damit Caddy
Zertifikate ausstellen kann. Die Emoji-Domain 🤔.tk bleibt auf Cloudflare und leitet per Redirect-Regel auf
`https://emin.de/` weiter. Caddy >= 2.8 verwenden; ältere Distro-Builds treffen ZeroSSL-`caddy_legacy_user_removed`-Fehler.

## Prüfen

```sh
curl -sI https://proud.xn--wp9h.tk/ | head -1                       # HTTP/2 200
curl -s -o /dev/null -w '%{http_code} %{size_download}\n' \
  https://proud.xn--wp9h.tk/assets/pdfs/abend_01.pdf               # 200 521139
npm test
```
