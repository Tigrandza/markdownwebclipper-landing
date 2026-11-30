<!-- Raw Markdown twin of the home page (/). Kept in sync manually. -->

# Markdown Web Clipper — Save Any Webpage as Clean Markdown

Free & MIT-licensed · Chrome · Manifest V3

Convert any webpage to high-fidelity Markdown and save it exactly where you keep your notes —
local folder, clipboard, download, Obsidian, or Gist. Runs on your device. No cleanup. No
account, no telemetry, works offline.

- [Add to Chrome — free](https://chromewebstore.google.com/detail/dpkinbemdemheacegfjbbkclcpbfedif?utm_source=markdownwebclipper.com&utm_medium=llms-txt&utm_campaign=home)
- [View source (MIT)](https://github.com/Tigrandza/markdown-web-clipper)

## Why it's different

Readability-based clippers flatten the parts that matter. Clipper runs Defuddle for
extraction, then Turndown + GFM for conversion — locally, on the page you're looking at.

1. **Tables survive** — Wikipedia infoboxes with `rowspan`/`colspan` come through as real GFM
   tables.
2. **Math stays math** — KaTeX and MathML render to `$…$` / `$$…$$`.
3. **Code keeps its language** — fenced blocks keep their language hint and indentation.
4. **No cloud round-trip** — extraction runs in your browser on the live DOM.
5. **One keystroke** — bind a shortcut; the popup remembers your last destination and format.
6. **Frontmatter that's yours** — title, URL, date, source, tags emitted as YAML you control.

## Five destinations, zero accounts

| Destination | Works offline | Best for |
|---|---|---|
| Local folder (File System Access API) | Yes | Obsidian & Logseq vaults — direct write, no sync server |
| Clipboard | Yes | Piping into an LLM (ChatGPT, Claude, Gemini) |
| .md download | Yes | One-off saves |
| Obsidian (`obsidian://` URI) | Yes | A specific vault + folder |
| GitHub Gist (Pro) | Needs network | Shareable, versioned snippets |

Four of five destinations work with the network unplugged. Only Gist — a publishing target —
needs to reach out.

## Privacy & security

Your pages stay on your device. No account, no cloud, no analytics.

- **Conversion runs locally.** Clipper reads a page only when you clip it (toolbar button,
  shortcut, or right-click menu) and turns it into Markdown inside your browser. Page content
  is never uploaded to us. No usage pixel, no error beacon, no "anonymous" stats.
- **No access to all your sites.** At install it asks for no "all websites" access. It works
  on the one tab you clip, at the moment you clip it. Wider access is optional and asked for
  only when you turn on a feature that needs it.
- **Open-source core (MIT).** The free edition's code is public at
  https://github.com/Tigrandza/markdown-web-clipper. Pro-only parts (licence check, Gist,
  multi-tab batch) are not in the public repo; what they send is listed below.

### Every permission, and why

| Permission | Why |
|---|---|
| `activeTab` | Read the tab you are clipping, only after you click or press the shortcut. |
| `scripting` | Run the clipping script in that one tab, at that moment. |
| `offscreen` | A hidden extension page where the HTML is converted to Markdown on your device. |
| `storage` | Keep your settings, templates and site rules in the browser. |
| `downloads` | Save the `.md` file to your computer. |
| `clipboardWrite` | Copy as Markdown. |
| `contextMenus` | The right-click "clip" menu items. |
| `alarms` | Re-check a Pro licence once an hour. Without a licence it does nothing. |
| Site access (optional) | Multi-tab batch (all sites), or full-chat capture on chatgpt.com / claude.ai only. Asked only when you turn it on. |
| `clipboardRead` (optional) | The Paste button and auto-paste. Asked only when you use it. |

### What leaves your device

Nothing, for a normal free clip with default settings. The only exceptions, each started by
something you choose:

- **Images**: only in an image mode that saves image files; downloaded from the site that
  already hosts them, without your cookies. The default mode keeps the links.
- **GitHub Gist** (Pro): the Markdown goes to GitHub with your own token.
- **Pro licence**: an hourly check sends the licence key and a random install ID. No email, no
  page data.
- **Restore purchase / prices**: Restore sends the email you type; the upgrade screen loads
  current prices.
- **Feedback forms**: "Report this problem" and the uninstall survey open a form; the URL
  carries the version, plus the error and site name for a problem report.

Full details: https://markdownwebclipper.com/privacy. Security issues:
support@markdownwebclipper.com.

## Pro — optional, one-time

The free edition is the whole product. Pro ($9 launch / $19 standard, one-time, lifetime) adds
GitHub Gist destination, co-located image folders, unlimited multi-tab batch, and multi-vault
routing. See [/pro-faq](https://markdownwebclipper.com/pro-faq).

Buy: [Buy Pro — $9 one-time](https://checkout.dodopayments.com/buy/pdt_0NfuGhRc7PfiD3aSfckyG) · [Restore a purchase](https://markdownwebclipper.com/restore)
