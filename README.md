<p align="center">
  <img src="assets/banner.svg" alt="strings-sheet-mcp: your app's translations live in Google Sheets, and Claude edits them" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Node.js-18%2B-0F7A45" alt="Node.js 18 or newer">
  <img src="https://img.shields.io/badge/TypeScript-5-0F7A45" alt="TypeScript 5">
  <img src="https://img.shields.io/badge/MCP-stdio-0F7A45" alt="MCP over stdio">
  <img src="https://img.shields.io/badge/languages-25-0F7A45" alt="25 languages">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-0F7A45" alt="MIT license"></a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#tools">Tools</a> ·
  <a href="#sheet-layout">Sheet layout</a> ·
  <a href="#troubleshooting">Troubleshooting</a>
</p>

An [MCP](https://modelcontextprotocol.io) server that lets Claude Code read and edit your localization strings in a Google Sheet. Translators keep working in the spreadsheet, and you add, fix and remove strings without leaving your editor.

## What you can ask

> Add a "Try again" button string to the Login section, translated into every language.

> Which strings do we have for the profile screen?

> Change the Turkish text of `general_confirm` to "Onayla".

> Delete `shop_screen_old_title`.

## Tools

| Tool | What it does |
|---|---|
| `list_features` | Lists every section with its keys |
| `get_strings` | Reads strings, filtered by section or by part of a key |
| `add_strings` | Adds new keys to a section, creating the section if needed. Refuses keys that already exist |
| `update_strings` | Changes only the translations you pass and leaves the rest alone |
| `delete_strings` | Deletes rows by key |

## Quick start

You need [Node.js](https://nodejs.org) 18 or newer, a Google account and [Claude Code](https://claude.com/claude-code).

### 1. Create a service account

1. In the [Google Cloud Console](https://console.cloud.google.com), create or pick a project.
2. Enable the **Google Sheets API** under **APIs & Services**.
3. Go to **IAM & Admin → Service Accounts** and create a service account.
4. Under **Manage keys**, add a **JSON** key and save the file somewhere private.

> [!CAUTION]
> The JSON key gives access to every sheet shared with the service account. Never commit it.

### 2. Share your sheet

Open the spreadsheet, click **Share**, and give the service account's email (`name@project.iam.gserviceaccount.com`) **Editor** access.

### 3. Build the server

```bash
git clone https://github.com/ercan/strings-sheet-mcp.git
cd strings-sheet-mcp
npm install
npm run build
```

### 4. Connect it to Claude Code

Run this from the `strings-sheet-mcp` folder with your own values:

```bash
claude mcp add strings-sheet --scope user \
  -e SPREADSHEET_ID=your-spreadsheet-id \
  -e SERVICE_ACCOUNT_JSON_PATH=/absolute/path/to/service-account.json \
  -e SHEET_NAME=your-tab-name \
  -- node "$PWD/dist/index.js"
```

Restart Claude Code, then ask it to *list the features in my strings sheet*.

<details>
<summary><b>Or edit the config by hand</b></summary>

<br>

Merge this into the top level of `~/.claude.json`. The file holds other settings too, so don't overwrite it.

```json
{
  "mcpServers": {
    "strings-sheet": {
      "type": "stdio",
      "command": "node",
      "args": ["/absolute/path/to/strings-sheet-mcp/dist/index.js"],
      "env": {
        "SPREADSHEET_ID": "your-spreadsheet-id",
        "SERVICE_ACCOUNT_JSON_PATH": "/absolute/path/to/service-account.json",
        "SHEET_NAME": "your-tab-name"
      }
    }
  }
}
```

To share the server with a team, put the same block in `.mcp.json` at the root of your project, and keep the key file out of git.

</details>

## Configuration

| Variable | Value |
|---|---|
| `SPREADSHEET_ID` | The part of the sheet's URL between `/d/` and `/edit` |
| `SERVICE_ACCOUNT_JSON_PATH` | Absolute path to the JSON key file |
| `SHEET_NAME` | Name of the tab at the bottom of the spreadsheet, including capitalisation. If unset, `Sheet1` is used |

## Sheet layout

Section headers go in column A, keys in column B, and translations from column C onwards:

| A | B | C | D | E | … |
|---|---|---|---|---|---|
| | **Key** | **English** | **German** | **French** | … |
| **// Main Menu** | | | | | |
| | `main_menu_play` | Play | Spielen | Jouer | … |
| | `main_menu_shop` | Shop | Geschäft | Boutique | … |
| **// Login** | | | | | |
| | `login_continue_with_google` | Continue with Google | Mit Google fortfahren | Continuer avec Google | … |

- **Row 1** holds the column titles. Keep it in place.
- **Section headers** need an empty column B. The `//` is optional.
- **Every key** must sit below a section header, or the server won't see it.

> [!IMPORTANT]
> The server goes by column position and doesn't read the language names in row 1. Your columns must follow the order below, or translations will land in the wrong language.

<details>
<summary><b>All 25 language columns</b></summary>

<br>

| Column | Language | Column | Language | Column | Language |
|:--:|---|:--:|---|:--:|---|
| `C` | English | `L` | Arabic | `U` | Chinese (Simplified) |
| `D` | German | `M` | Finnish | `V` | Japanese |
| `E` | French | `N` | Croatian | `W` | Korean |
| `F` | Spanish | `O` | Hungarian | `X` | Thai |
| `G` | Italian | `P` | Macedonian | `Y` | Indonesian |
| `H` | Portuguese | `Q` | Romanian | `Z` | Filipino |
| `I` | Turkish | `R` | Slovene | `AA` | Russian |
| `J` | Polish | `S` | Malay |  |  |
| `K` | Swedish | `T` | Chinese (Traditional) |  |  |

To use other languages, change `LANGUAGES` in `src/index.ts`, along with the tool parameters and column mappings that repeat the list.

</details>

## Troubleshooting

| Problem | Fix |
|---|---|
| `Sheet tab "…" not found` | `SHEET_NAME` must match the tab exactly. The error lists the tabs it found |
| `Service account JSON file not found` | Use an absolute path in `SERVICE_ACCOUNT_JSON_PATH` |
| Google reports a permission error | Share the sheet with the service account's email as **Editor** |
| Claude doesn't see the tools | Run `claude mcp list` to check the connection, then restart Claude Code |
| Code changes have no effect | Run `npm run build` and restart Claude Code |

## Development

```bash
npm run dev     # recompile on every change
npm run build   # compile once to dist/
```

The whole server is in [`src/index.ts`](src/index.ts), built on the [MCP TypeScript SDK](https://github.com/modelcontextprotocol/typescript-sdk) and the [Google APIs client](https://github.com/googleapis/google-api-nodejs-client).

## License

[MIT](LICENSE). Use it, change it and share it freely. Issues and pull requests are welcome.
