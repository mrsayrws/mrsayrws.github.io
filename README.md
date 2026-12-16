# mrsayrws.github.io

Source of the personal site at <https://mrsayrws.github.io/> — profile, project
pages, technical writing and contact links for Mr Sayrws (mrsayrws).

Static HTML and CSS only: no trackers, no cookies, no external JavaScript.

## Pages

| Path | Content |
|---|---|
| `/` | Profile, all 19 projects grouped by category, writing highlights, contact |
| `/projects/` | Project index: every repository, organised in five categories |
| `/buildforge/` | BuildForge — universal Windows build console |
| `/golem-link/` | GOLEM LINK — LAN-only workstation link |
| `/golem-tablet/` | GOLEM TABLET — Android tablet diagnostics for Windows |
| `/stopstealer/` | StopStealer (HellStorm) — real-time token-grabber blocker |
| `/ad-blocker/` | Ad Blocker — no-root Android DNS blocker |
| `/app2fa/` | App2FA — offline TOTP authenticator with an encrypted vault |
| `/linuxreaderpro/` | LinuxReader Pro — read-only disk, recovery and DVR workbench |
| `/chess-ai-master/` | Chess AI Master — served by the `chess-ai-master` repository's own GitHub Pages site (`docs/`) |
| `/esp32-wifi-audit/` | esp32-wifi-audit — ESP32 802.11 auditing firmware |
| `/black-nights/` | Black Nights — seven-chapter Godot 4.7 platformer |
| `/Browser-Hell/` | Browser-Hell — served by the `Browser-Hell` repository's own GitHub Pages site (`docs/`) |
| `/win10-taskbar/` | Windows 10 Glass Centered Taskbar |
| `/spicetify-fix/` | Spicetify Fix — run the installer non-elevated |
| `/discord-scripts/` | discord-scripts — small Discord API v10 utilities |
| `/sheraton-temp-vc/` | Sheraton Temp VC — join-to-create Discord rooms |
| `/rdb/` | RDB — private ephemeral Windows sandbox workflow |
| `/rustyfiles/` | rustyfiles fork — Welpeper Live behind the transparent desktop cover |
| `/token-grabber-analysis/` | Sanitised token-stealer sample for defensive study |
| `/osint-harvester/` | Archived OSINT research prototype (do not run) |
| `/blog/` | Technical writing index |
| `/blog/live-wallpaper-workerw-rustyfiles.html` | WorkerW, live wallpapers and the rustyfiles fork |
| `/blog/discord-token-grabbers.html` | How token grabbers work and how to stop them |
| `/blog/adb-fastboot-windows-guide.html` | ADB/fastboot diagnostics on Windows |
| `/blog/android-dns-ad-blocking.html` | Rootless DNS filtering via `VpnService` |
| `/blog/totp-vault-dotnet.html` | TOTP vault design: AES-GCM, PBKDF2, failure modes |
| `/press.html` | Bio, topics and media assets |
| `/feed.xml` | RSS feed for the writing |
| `/sitemap.xml` | Sitemap for search engines |
| `/404.html` | Not-found page (served automatically by GitHub Pages) |

## Assets

`assets/` holds the shared stylesheet (`site.css`), the SVG favicon
(`favicon.svg`), the social card (`og.png`), the YouTube channel banner and a
thumbnail template. `assets/buildforge/` and `assets/projects/<slug>/` hold the
screenshots used on project pages. `site.css` is the only stylesheet.

Two project paths are not stored in this repository: GitHub Pages project
sites take precedence over the user site for `/Browser-Hell/` and
`/chess-ai-master/`, so those pages live in the `docs/` folders of the
`Browser-Hell` and `chess-ai-master` repositories.

## Editing

There is no build step and no dependency. Open `index.html` in a browser to
preview. Keep absolute paths (`/assets/...`) so the site works from the domain
root. When adding a project: create `<slug>/index.html`, add a card to
`/projects/` and the home page, add the URL to `sitemap.xml`, and update the
table above.
