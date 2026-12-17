# necmettincimen.github.io

Personal portfolio site of Necmettin Çimen, Senior Software Engineer (Full Stack · .NET, Node.js, React · AI agents & developer tooling).

**Live:** <https://necmettincimen.github.io/>

## Stack

- Static HTML + CSS, no build step
- Served by GitHub Pages
- Optional self-hosting with Docker (`nginx:alpine`)

## Run locally

```bash
# any static server
python -m http.server 8080

# or with Docker
docker compose up -d --build
```

## Files

| File | Purpose |
|---|---|
| `index.html`, `styles.css` | Page and styles |
| `404.html` | Not-found page |
| `og.png`, `favicon.svg` | Social preview image and icon |
| `robots.txt`, `sitemap.xml` | SEO |
| `Dockerfile`, `nginx.conf`, `docker-compose.yml` | Container hosting |

## License

Based on a free HTML template by HTML Codex; see [LICENSE.txt](LICENSE.txt).
