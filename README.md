# Ray Thurman

Software engineer · Army vet.

I build Muninn, a local-first Markdown notebook in Rust, and land navigation map sheets that I sell as digital downloads. Lately I've also been building in Blood, a new systems language.

**[Portfolio](https://www.raythurman.dev)** · **[Agency](https://www.ravenwoodsoftware.dev)** · **[Maps](https://www.ravenwoodsoftware.dev/maps)** · **[UI kit](https://ui.ravenwoodsoftware.dev)** · [LinkedIn](https://linkedin.com/in/raythurman2386) · [X](https://x.com/ray_thurman) · [Sponsor](https://github.com/sponsors/raythurman2386)

---

## About

I'm Ray, a full stack software engineer based in Southeast Oklahoma.

- Background in software development with Python, Go, and Next.js, including geospatial workflows for the USGS National Map
- These days most of my time goes to Muninn and my land navigation maps
- I also build coding-agent harnesses, terminal UIs, and homelab systems in Rust and Go, a lot of it from a Raspberry Pi
- Since Blood came out in December, I've been writing packages and small apps in it
- I run [SaiyanPrints](https://www.saiyanprints.com), where I sell 3D-printable designs

---

## Latest posts

- [Why I Built Muninn, a Local-First Markdown Notebook in Rust](https://www.raythurman.dev/blog/why-i-built-muninn-local-first-markdown-notebook-rust)
- [How SaiyanPrints Builds 1:64 Car Packs in Blender and SolidCraft](https://www.raythurman.dev/blog/how-saiyanprints-builds-164-car-packs-in-blender-and-solidcraft)
- [Rebuilding My Wife's Candle Shop Off Shopify, with a Bot Team Helping](https://www.raythurman.dev/blog/rebuilding-my-wifes-candle-shop-off-shopify)

---

## What I'm focused on

### Muninn

[GitHub](https://github.com/raythurman2386/muninn) · [Website](https://muninn.ravenwoodsoftware.dev/) · [Latest release](https://github.com/raythurman2386/muninn/releases/latest)

Muninn is a local-first Markdown notebook built in Rust on Rune. You point it at a folder and the `.md` files in it are the whole database, so every note stays readable in any editor. It draws your `[[wikilinks]]` as a graph, has a whiteboard that edits `.excalidraw` files in place, and puts Kanban boards inside plain Markdown notes. Sync is optional and goes through GitHub, Google Drive, or Tailscale, and notes can be locked with a password. It runs on Linux, macOS, and Windows, with Windows builds in the Microsoft Store, and there is an Android version too. Since v0.21.0 it can also recognize text in images and scanned PDFs locally, if you turn that on. v0.22.0 came out on December 26, 2026.

### Land navigation maps

[Map store](https://www.ravenwoodsoftware.dev/maps) · [landnav-rs on GitHub](https://github.com/raythurman2386/landnav-rs) · [blood-landnav on GitHub](https://github.com/raythurman2386/blood-landnav)

I make landnav-style topographic map sheets of real places from public terrain and open map data. Each sheet is 1:50,000 scale with shaded relief, contours, a 1 km MGRS grid, and a declination diagram. The catalog covers places like Giant's Causeway, White Sands, Mount St. Helens, and Fort Sill. Sheets are sold as digital downloads on the [Ravenwood Software map store](https://www.ravenwoodsoftware.dev/maps), and custom maps can be commissioned there.

[landnav-rs](https://github.com/raythurman2386/landnav-rs) is the open-source Rust version of how these maps are made. It's a config-driven pipeline: one JSON file per area, terrain from USGS 3DEP, Copernicus GLO-30, or SRTM, OpenStreetMap vectors, contours, the MGRS grid, and the sheet layout, rendered with the RustGIS CLI. The publishing and video side isn't included.

[blood-landnav](https://github.com/raythurman2386/blood-landnav) (LandNav Field Kit) is a pure-Blood geospatial kernel for the same maps, with a native CLI and a WebAssembly demo.

### Blood

[Blood](https://blood-lang.org) is a new systems language from Anomaly. Since it came out on December 22, 2026, I've been building with it:

| Project | What it is |
|---------|------------|
| [blood-wikilink](https://github.com/raythurman2386/blood-wikilink) | Obsidian-style wikilinks, headings and block references for Markdown, in pure Blood. My first Blood package |
| [muninn-vault-lint](https://github.com/raythurman2386/muninn-vault-lint) | Read-only Muninn vault linter in Blood: broken wikilinks, heading and block fragments, duplicate titles |
| [blood-vault](https://github.com/raythurman2386/blood-vault) | Pure-Blood read-only toolkit for Muninn and Obsidian vaults, with a CLI and stdio MCP server |
| [blood-frontmatter](https://github.com/raythurman2386/blood-frontmatter) | Flat YAML-style frontmatter reader for Markdown, in pure Blood |
| [blood-landnav](https://github.com/raythurman2386/blood-landnav) | LandNav Field Kit, a pure-Blood geospatial field kit for my land nav maps |
| [bloodsheds](https://github.com/raythurman2386/bloodsheds) | Pure-Blood port of pysheds for raster hydrology, with a CLI and WebAssembly build |
| [dropet](https://github.com/raythurman2386/dropet) | A tiny blood-drop desktop pet in pure Blood, with a [pure-Rust port](https://github.com/raythurman2386/dropet-rs) |
| [rook](https://github.com/raythurman2386/rook) | A Starship-compatible cross-shell prompt written in pure Blood |
| [blood-ttfx](https://github.com/raythurman2386/blood-ttfx) | Terminal text effects in pure Blood: all 37 ttfx effects, a screensaver mode, `.ttfx` motion cartridges and HTML export |
| [bleedwire](https://github.com/raythurman2386/bleedwire) | A ripwire-style code map for Blood projects, written in Blood: find where to make a change, what it could break and which tests to run, with a CLI and stdio MCP server |

---

## Other projects

| Project | Link | Notes |
|---------|------|-------|
| GoForge | [GitHub](https://github.com/raythurman2386/goforge) · [Docs](https://goforge-docs-app.ravenwoodsoftware.dev/) | Self-hosted Go + HTMX PaaS: Git deploys, auto SSL, one-click services |
| Huginn | [GitHub](https://github.com/raythurman2386/huginn) | My coding-agent harness in Rust, formerly called Raven |
| Hearth | [GitHub](https://github.com/raythurman2386/hearth) | Control surface for Huginn, Codex, and Grok |
| Pimarchy | [GitHub](https://github.com/raythurman2386/pimarchy) · [Docs](https://raythurman2386.github.io/pimarchy/) | Pi OS Lite → Hyprland desktop |
| ravenwood-ui | [ui.ravenwoodsoftware.dev](https://ui.ravenwoodsoftware.dev) · [GitHub](https://github.com/raythurman2386/ravenwood-ui) | Public UI kit / registry |
| SaiyanPrints | [saiyanprints.com](https://www.saiyanprints.com) | 3D-printable designs |
| Portfolio | [raythurman.dev](https://www.raythurman.dev) | Personal site and blog |
| Ravenwood Software | [ravenwoodsoftware.dev](https://www.ravenwoodsoftware.dev) | Agency for client work |

---

## Stack

Rust · Blood · Go · Python · TypeScript · Next.js · Sanity · Vercel · Docker · Linux

---

## Private work

Some agent, client, and GIS tooling stays private. If you want to talk shop or a contract, [email](mailto:raymondthurman5@gmail.com) or [LinkedIn](https://linkedin.com/in/raythurman2386) is fine.

---

*Last updated: 2026-12-28*
