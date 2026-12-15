# Dhamma.Gift — Pāli Canon MCP Server

<p align="center">
  <img src="./img/logo.png" alt="Dhamma.Gift logo" width="128" height="128">
</p>

[![MCP Registry](https://img.shields.io/badge/MCP%20Registry-gift.dhamma%2Fpali--canon-7a5c2e)](https://registry.modelcontextprotocol.io/v0/servers?search=gift.dhamma)
[![Hosted](https://img.shields.io/badge/hosted-api.dhamma.gift%2Fmcp-7a5c2e)](https://dhamma.gift/docs/tech/mcp)
[![Editions](https://img.shields.io/badge/P%C4%81li%20editions-6-7a5c2e)](https://dhamma.gift/docs/compare)
[![Languages](https://img.shields.io/badge/translations-RU%20%C2%B7%20EN%20%C2%B7%20more-7a5c2e)](https://dhamma.gift/)
[![Free](https://img.shields.io/badge/no%20key-free%20%C2%B7%20read--only-7a5c2e)](https://dhamma.gift/docs/tech/mcp)
[![Glama](https://glama.ai/mcp/connectors/gift.dhamma/pali-canon/badges/score.svg)](https://glama.ai/mcp/connectors/gift.dhamma/pali-canon)
[![Dataset](https://img.shields.io/badge/dataset-CC%20BY%204.0-7a5c2e)](https://huggingface.co/datasets/dhammagift/dg-dataset)

The Pāli Suttas and Vinaya for any AI assistant: the Pāli root text line by line with Russian and English
translations, **six Pāli editions compared word by word**, and **every term as the Suttas and the Vinaya define it**.
The same texts and the same search engine as [dhamma.gift](https://dhamma.gift).

Free, no account, no API key — one address, `https://api.dhamma.gift/mcp`, and your assistant reads the canon itself instead of retelling it from memory.

<p align="center">
  <img src="./img/compare-editions.png" alt="SN 56.11 in four Pāli editions side by side, the differing letters highlighted" width="900">
  <br><sub>SN 56.11 in Siam Rath, Buddha Jayanti, Chaṭṭha Saṅgāyana and the printed Mahāsaṅgīti, the differing letters marked</sub>
</p>

## ✨ Features

- 📜 **Six Pāli editions, word by word** — Siam Rath (Thailand), Buddha Jayanti (Sri Lanka), Chaṭṭha Saṅgāyana
  (Myanmar), the Mahāsaṅgīti (as printed in 2005 and in digital form) and the PTS editions, for the whole canon, with the
  differing words marked and each edition's license stated. No other MCP server does this.
- 📖 **A term by the Canon's own definition** — for ~600 terms: the Pāli line where the Suttas or the Vinaya define it
  (*Katamañca, bhikkhave, dukkhaṁ? …*), its other uses and the similes built on it. Plus the Digital Pāli Dictionary and
  20+ Sanskrit dictionaries (Monier-Williams, Edgerton's BHS…).
- 🔎 **Literal Pāli search with regular expressions** — every word form across the canon; `kata.*dukkha`,
  `vucc.*dukkha` find the canon's own definitions. The suttas that define a term come first.
- 🌍 **Translations aligned with the Pāli, segment by segment** — Dhamma.Gift's own Russian translation from the Pāli,
  Ṭhānissaro Bhikkhu's English (1,400+ suttas), A. Ya. Syrkin, SV (theravada.ru) and others. The translator is always named.
- 🌕 **Uposatha days by the Suttas** — the 8th, 14th and 15th by the real Moon, for any place on Earth, sunset to sunset.
- 🔗 **A link to the exact line in every answer** — and a link to the Compare view with all the editions, so the reader
  checks the quote in one click.
- 🧭 **Comes with a short instruction for the assistant** — a teaching is checked against the Suttas and the Vinaya
  (AN 4.180), a term means what the Suttas define it as, every quoted line is linked.

## 🚀 Quick Start

### 🌐 No setup — connect to the public server

| Endpoint | Transport |
|---|---|
| `https://api.dhamma.gift/mcp` | Streamable HTTP · no login · read-only |

**🟠 Claude** (claude.ai; then also the phone and desktop apps) — *Customize → Connectors → Add custom connector*.
Name `Dhamma.Gift`, URL: the address above, no sign-in.

**⌨️ Claude Code**

```bash
claude mcp add --transport http dhamma-gift https://api.dhamma.gift/mcp
```

**🟢 ChatGPT** — *Settings → Plugins → Browse directory → Add → Custom MCP server*, Server URL: the address above,
No authentication. Then pick Dhamma.Gift in the **+** menu of a new chat.

**🔵 Gemini CLI**

```bash
gemini extensions install https://github.com/dhammagift/dg-mcp
# or: gemini mcp add --transport http dhamma-gift https://api.dhamma.gift/mcp
```

**⚫ Grok** — [grok.com/connectors](https://grok.com/connectors) → *New Connector → Custom*, the address above, no authentication.

**🟠 Mistral Le Chat** — *Connectors → + Add Connector → Custom MCP Connector*: name `dhamma-gift`, the address above, no authentication.

**🖱️ Cursor, VS Code, Windsurf and other clients** — add a remote MCP server:

```json
{
  "mcpServers": {
    "dhamma-gift": { "type": "http", "url": "https://api.dhamma.gift/mcp" }
  }
}
```

🧪 **Try it before connecting**: on [Glama](https://glama.ai/mcp/connectors/gift.dhamma/pali-canon) you can browse the tools, see the quality score and call them online in the MCP Inspector.

Step-by-step guide with pictures: **[dhamma.gift/docs/tech/mcp](https://dhamma.gift/docs/tech/mcp)**

### 💻 Run it yourself (your own copy, offline)

The server is part of Dhamma.Gift itself, so running the site gives you the MCP server too — the same texts and database, on your machine:

```bash
git clone https://github.com/dhammagift/dg-node.git
cd dg-node
./scripts/setup.sh     # clones the texts, builds the search database dg.db (~900 MB)
./scripts/start.sh     # → http://localhost:3000, MCP at http://localhost:3000/mcp
```

Requires Node.js 22.5+, npm and git. Then point your client at `http://localhost:3000/mcp`:

```bash
claude mcp add --transport http dhamma-gift-local http://localhost:3000/mcp
```

Full guide: [Installation and running](https://dhamma.gift/docs/installation).

### 💬 Try asking

- *"How do the Suttas themselves define dukkha? Quote the Pāli."*
- *"Compare SN 56.11:4.2 across the Pāli editions — where do they differ?"*
- *"Find the simile of the turtle and quote the Pāli with an English translation."*
- *"What does the dictionary say about upādāna: where do the Suttas define it?"*
- *"Show MN 10 in Pāli with Ṭhānissaro's translation."*
- *"When are the next Uposatha days in Bangkok?"*

## 📦 MCP Tools (7)

| Tool | What it does |
|---|---|
| `search` | Literal / regex search over the Suttas and the Vinaya: a census of every matching sutta (id, title, matches, reader link), the defining suttas first; the matched Pāli lines on request |
| `get_text` | A sutta by id (`dn22`, `mn1`, `sn56.11`): the Pāli of every segment, translations by language or translator, other editions line by line |
| `compare_editions` | A sutta, a line or a range in the six editions: a summary per edition (license, lines present, missing, differing) and the differing words |
| `compare_translations` | One segment in the Pāli and every available translation side by side |
| `dictionary` | The definition of a term in the Suttas or the Vinaya (Pāli line + place), its uses and similes; Digital Pāli Dictionary; Sanskrit dictionaries |
| `list_structure` | What texts exist: collections, books, suttas with titles, translation languages and translators |
| `uposatha` | Uposatha days for the next N days at a place, with sunset, dawn and noon times |

## 🏗️ How it works

The server is part of Dhamma.Gift itself ([`core/mcp-server.js`](https://github.com/dhammagift/dg-node/blob/main/core/mcp-server.js)
in [dhammagift/dg-node](https://github.com/dhammagift/dg-node)): Node.js + SQLite FTS5, the same database the site,
the Android/iOS app and the Telegram bot read. What the assistant gets is exactly what a reader sees on dhamma.gift.

## 📜 Data Sources & Licenses

| Source | License |
|---|---|
| Siam Rath (E-Tipitaka) | no license stated by the source |
| Buddha Jayanti Tipiṭaka (tipitaka.lk) | CC BY-ND 4.0 |
| Chaṭṭha Saṅgāyana Tipiṭaka (Vipassana Research Institute) | free for non-commercial use |
| Mahāsaṅgīti as printed, 2005 (Dhamma Society, tipitaka2500.github.io) | CC0 |
| Mahāsaṅgīti Tipiṭaka (the site's base Pāli text, via SuttaCentral bilara-data) | CC0 |
| PTS editions (GRETIL, input by the Dhammakaya Foundation) | CC BY-SA 4.0 |
| Dhamma.Gift's Russian translation and glossary ([dataset](https://huggingface.co/datasets/dhammagift/dg-dataset), [DOI](https://doi.org/10.5281/zenodo.23491473)) | CC BY 4.0 |
| Other translations | their translators' terms, named in every answer |

## 🔗 More from Dhamma.Gift

- 🌐 [dhamma.gift](https://dhamma.gift) — search, reader, 6 editions, voice, memorization
- 📱 Apps for Android and iOS · 📖 [Dictionary](https://dict.dhamma.gift) · 🌕 [Uposatha calendar](https://dhamma.gift/uposatha-calendar)
- 📚 [Principles by the Suttas](https://dhamma.gift/docs/sutta/) · [Glossary](https://dhamma.gift/docs/glossary/) · [llms-full.txt](https://dhamma.gift/llms-full.txt)

