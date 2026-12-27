# AI Connect Demo

A minimal, dependency-free demo of [TensorPass AI Connect](https://github.com/tensorpass/aiconnect):
an AI chat on a static page that answers on each visitor's own ChatGPT, Claude,
Gemini or OpenRouter account, through AI Wallet. The site holds no provider key
and pays nothing per answer.

The chat is grounded in the page itself. A local `search_projects` tool exposes
the project list rendered on the page, so answers about projects, skills and
experience come from that data instead of the model's memory.

## Demo walkthrough

Live at <https://renohidayat.github.io/aiconnect-portfolio-demo/>. Screenshots
below are from the deployed page, captured 27 December 2026.

**1. The page.** One static HTML file. The chat launcher sits in the corner;
the page itself explains that answers run on the visitor's own account.

![Demo home page with the AI Connect chat launcher in the corner](docs/step-1-home.png)

**2. The data the chat searches.** Five projects, rendered as cards from the
same `PROJECTS` array the local `search_projects` tool reads, so the visible
page and the chat's answers cannot drift apart.

![Project cards the chat can search](docs/step-2-projects.png)

**3. The chat panel.** Opening the launcher shows the connect window: add AI
Wallet, or sign in with TensorPass / OpenRouter. No account is connected in
this screenshot, so no answer is shown — connect your own account on the live
page and ask, for example, "Which projects use Laravel?"

![AI Connect chat panel showing the connect options](docs/step-3-chat.png)

**4. The result.** Asked "Which projects use Laravel?", the chat runs the
local `search_projects` tool and answers from the page data: the FEB UNSAP
Portal, with its stack and scale. Visitors get a few free answers on this
site before connecting their own AI account.

![Chat answer grounded in the page data via the search_projects tool](docs/step-4-result.png)

## Run it locally

No build step and no package install. Serve the folder with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` as a `file://` URL will render the page, but the site key
only works on `https://<your-domain>` and on `http://localhost` /
`http://127.0.0.1` at any port, so use the local server for the chat itself.

## Add your site key

Every site that uses AI Connect needs a site key. The key is public by design:
it starts with `tpk_`, belongs in the page's code, and grants no access by itself.

1. Sign in to TensorPass and create a key for your domain at
   <https://plan.tensorpass.app/sites>, or from a terminal with Node.js:

   ```bash
   npx @tensorpass/aiconnect site-key your-domain.example
   ```

2. In `index.html`, replace the placeholder on the script tag:

   ```html
   <script src="https://cdn.jsdelivr.net/npm/@tensorpass/aiconnect-elements@0.1/dist/aiconnect-elements.js"
     data-site-key="tpk_REPLACE_WITH_YOUR_SITE_KEY" defer></script>
   ```

3. After deploying, publish the key on your domain so TensorPass can verify it
   (this is what lists the site in Explore). Put this line in
   `.well-known/tensorpass-site.txt` — a template is included in this repo:

   ```
   tensorpass-key=tpk_your_key_here
   ```

   A DNS TXT record named `_tensorpass.<your-domain>` with the same line works too.

## How it works

```
Visitor ──▶ AI Wallet (extension / app) ──▶ Visitor's AI provider
   ▲                                              │
   └────────────── streamed answer ◀──────────────┘
        ▲
        │ tool call: search_projects(query)
   This page (static, no backend)
```

- One script tag loads the Web Components build from jsDelivr; one
  `<aiconnect-chat variant="popup">` element renders the chat.
- The element's `tools` property (`listTools` / `callTool`) is set before the
  SDK loads. The SDK adopts the value when the element is defined.
- `PROJECTS` in `index.html` is the single source of truth: the visible cards
  and the tool search read from the same array.
- No `mcp` attribute is set, because this demo has no MCP server. Pointing it
  at an address with no server behind it would fail every question. A site with
  real data would expose an MCP server and add `mcp="/api/mcp"` instead of, or
  alongside, the local tool.

## Notes and limits

- Visitors need AI Wallet with a connected AI account, or they can sign in from
  the connect window (OpenRouter, or the TensorPass plan when a site key is set).
- With a valid site key, a visitor with neither wallet nor account still gets a
  small number of free answers per day before being invited to sign in.
- This is a demo, not a product: the data set is five projects, searched by
  keyword. It is intentionally small enough to read in one sitting.

## Licence

MIT — see [LICENSE](LICENSE). AI Connect itself is Apache-2.0.
