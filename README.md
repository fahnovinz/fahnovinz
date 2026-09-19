<h1 align="center">Fahrezi Nova Inzaghi</h1>

<p align="center">
  Indie developer · open-source · privacy-first · Indonesia
</p>

<p align="center">
  <a href="https://github.com/fahnovinz/inz-ecosystem">
    <img src="https://img.shields.io/badge/platform-INZ_Ecosystem-0ea5e9?style=for-the-badge" alt="INZ Ecosystem" />
  </a>
  <a href="https://github.com/fahnovinz/vraxtal-vault">
    <img src="https://img.shields.io/badge/flagship-VRAXTAL_VAULT-111827?style=for-the-badge" alt="VRAXTAL VAULT" />
  </a>
</p>

---

**Hey, I'm Fahrezi** — I ship practical open-source systems: developer tooling **and** real self-hosted products.

### [INZ Ecosystem](https://github.com/fahnovinz/inz-ecosystem)

Modular indie platform:

| Layer | What |
|-------|------|
| **★ Product** | **[VRAXTAL VAULT](https://github.com/fahnovinz/vraxtal-vault)** — encrypted personal vault (docs, photos, video) |
| **Tools** | `inz products` · `stats` · `health` · `badges` — GitHub portfolio & OSS hygiene |

Zero runtime dependencies, Node 18+:

```bash
git clone https://github.com/fahnovinz/inz-ecosystem.git
cd inz-ecosystem

node bin/inz.js products
node bin/inz.js health fahnovinz/vraxtal-vault fahnovinz/inz-ecosystem
```

`inz health` scores a repo out of 100 and tells you what to fix, not just what's missing:

```text
  Score   85/100 (Good)

  Next steps
  → Add 3–8 topics in repo settings to make the project discoverable. (+10)
```

### [VRAXTAL VAULT](https://github.com/fahnovinz/vraxtal-vault)

Flagship product — self-hosted, AES-256-GCM at rest, scrypt-wrapped data key,
loopback-only app, Cloudflare Tunnel ready. MIT. Production-shaped: deploy
scripts, systemd units, backups, SECURITY.md, CI, tests.

```bash
git clone https://github.com/fahnovinz/vraxtal-vault.git
cd vraxtal-vault
npm ci
npm run init:secrets    # local master password + wrapped data key
npm start               # → http://127.0.0.1:3002
```

**Stack:** JavaScript · Node.js · Express · SQLite · PowerShell · systemd · Cloudflare Tunnel

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=fahnovinz&show_icons=true&theme=default&hide_border=true&count_private=false" alt="GitHub stats for fahnovinz" />
</p>

<p align="center">
  <a href="https://github.com/fahnovinz/inz-ecosystem">inz-ecosystem</a>
  ·
  <a href="https://github.com/fahnovinz/vraxtal-vault">vraxtal-vault</a>
  ·
  <a href="https://github.com/fahnovinz/inz-ecosystem/blob/main/docs/ecosystem.md">ecosystem story</a>
</p>
