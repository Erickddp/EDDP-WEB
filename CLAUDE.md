# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Single-page landing for **EDDP Servicios Contables**: preventa de la declaración anual 2026 para asalariados (saldo a favor). Plain static site, no build, no framework, no tests.

## Files

- `index.html` — The whole page: inline CSS and JS. Contact is only via WhatsApp links (`wa.me/525534806184`) with a prefilled message; the diagnostic quiz builds the message. `utm_source`/`utm_content` (or `src`/`ad`) query params are appended to the message as `[origen: ...]`.
- `saldo-a-favor.html` — Redirect to `/`, preserving the query string.
- `CNAME` — Custom domain `web.erickddp.com` (DNS at GoDaddy: CNAME `web` → `erickddp.github.io`).

The previous multi-section site (services, legal pages, styles.css, script.js) is in git history at commit `a74e796`.

## Rules

- Never promise refund amounts or "garantizado". First person singular ("yo"), never "nosotros".
- A copy of this page is also served by n8n at `n8n.erickddp.com/webhook/saldo-a-favor`; keep it in sync or retire it.
- Privacy notice link points to `https://erickddp.com/aviso-privacidad.html` (external).
- Never commit live webhook URLs; the repo is public.

## Deployment

GitHub Pages from `main`, root folder. Pushing to `main` publishes.
