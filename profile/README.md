<h1 align="center">Coneshare</h1>

<p align="center"><strong>Open-source, self-hosted alternative to DocSend and Virtual Data Room (VDR) software</strong></p>
<p align="center">Share sensitive files with dynamic watermarks, NDA gates, and page-by-page analytics on your own servers.</p>

![Coneshare UI](https://raw.githubusercontent.com/coneshare/.github/refs/heads/main/profile/demo.png)

---

Coneshare is an MIT-licensed, self-hosted virtual data room and document analytics platform with no per-seat pricing.

Upload files directly to your own server, or import selected files from Nextcloud, Google Drive, or Dropbox with one-click refresh when the source file changes. Files are stored on local disk by default so you can spin up an instance with Docker Compose without configuring external object storage first.

[Main Repository](https://github.com/coneshare/coneshare) · [Docker Compose](https://github.com/coneshare/coneshare-compose) · [Live Demo](https://www.coneshare.com/demo) · [Docs](https://docs.coneshare.com/en/) · [Setup & Managed BYOC](https://www.coneshare.com/pricing) · [Forum](https://github.com/orgs/coneshare/discussions)

If Coneshare is useful for your team, please consider starring [coneshare/coneshare](https://github.com/coneshare/coneshare).

---

## What is included in the open-source edition

- **Structured data rooms & multi-link permissions**: Organize documents and videos into branded data rooms, create multiple share links with per-folder visibility and expiry dates, and update underlying files while keeping the same link.
- **Access gates & dynamic watermarks**: Passwords, email OTP verification, domain allowlists, click-through NDAs, download controls, and dynamic watermarks (viewer email, IP, timestamp) that are also embedded server-side into downloaded PDFs.
- **Page-by-page analytics & webhooks**: Track reading duration per page, video watch segments, and return visits, with Slack, email, and webhook notifications.
- **Cloud import & remote MCP**: Import selected files from Nextcloud, Google Drive, or Dropbox with one-click version refresh, plus a built-in remote MCP server for ChatGPT, Claude, Gemini, Cursor, and CLI agents.
- **Self-hosted & multi-arch**: Runs via Docker Compose with multi-arch images (`linux/amd64` and `linux/arm64`) and an optional ClamAV profile for scanning uploaded files.

---

## Common use cases

- **Fundraising & M&A data rooms**: Share pitch decks, financial models, and diligence folders with investors or buyers without per-seat fees.
- **Client proposals & contracts**: Send commercial quotes and legal files with link-level access rules and real-time reading alerts.
- **Confidential internal distribution**: Share board packs, executive briefings, or sensitive internal policies with dynamic watermarks and read tracking.

---

## Repositories

- **[coneshare](https://github.com/coneshare/coneshare)**: Main product (Django/DRF backend, Go delivery and streaming service, React/Vite frontend, and FastMCP remote server)
- **[coneshare-compose](https://github.com/coneshare/coneshare-compose)**: Production Docker Compose deployment (`linux/amd64` and `linux/arm64`)

---

## Community & license

- **Docs**: https://docs.coneshare.com/en/
- **Discussions**: https://github.com/orgs/coneshare/discussions
- **Email**: dev@coneshare.com
- **License**: MIT License
