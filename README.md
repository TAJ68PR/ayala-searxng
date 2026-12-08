# Ayala PC Repair search — SearXNG changes

The search engine at https://ayala-pc-repair.com runs [SearXNG](https://github.com/searxng/searxng)
(the official `searxng/searxng` Docker image) with the small changes in this repository.

SearXNG is licensed under the GNU Affero General Public License v3.0 or later (AGPL-3.0-or-later).
This repository publishes the modified source of the site, as that license asks.

## Changes from upstream SearXNG

| File | What it changes |
| --- | --- |
| `templates/simple/index.html` | Replaces the SearXNG logo on the home page with the Ayala PC Repair logo and the text "Search powered by SearXNG". Based on SearXNG's `searx/templates/simple/index.html`. |

Everything else is unmodified SearXNG.

## How it is used

Both files are mounted read-only into the SearXNG container in `docker-compose.yaml`:

```yaml
- ./custom/index.html:/usr/local/searxng/searx/templates/simple/index.html:ro
- ./custom/ayala-logo.png:/usr/local/searxng/searx/static/themes/simple/img/ayala-logo.png:ro
```

The footer of every page links back to this repository ("Site source code"), set in SearXNG's `settings.yml`:

```yaml
brand:
  custom:
    links:
      "Site source code": https://github.com/TAJ68PR/ayala-searxng
```

## Logo

`static/ayala-logo.png` is the Ayala PC Repair logo. It is not part of SearXNG, is not covered by the AGPL,
and all rights to it are reserved. Please don't reuse it.
