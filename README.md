# UseMyContext for Perplexity

[MIT license](./LICENSE) | [usemycontext.ai](https://usemycontext.ai) | [Docs](https://usemycontext.ai/docs)

UseMyContext.ai is the AI Context Manager you own. This plugin brings it into Perplexity Computer: connect
once and Perplexity answers with your context already in the room - who you are, what you are working on,
what your files and clouds say - instead of starting from zero every time.

## What it adds

- **A connector** to `https://mcp.usemycontext.ai/mcp` (remote MCP, streamable HTTP). You sign in with
  your own UseMyContext account; no key is stored in this repo or in Perplexity's files.
- **A skill** that tells Perplexity when to use it: whenever a question touches you personally, it checks
  your context and documents before guessing.

## The 13 tools the connector brings

| Tool | What it does |
|---|---|
| `profile` | The user's compiled context: who they are, how they work, what they are working on. Call it first. |
| `list_profiles` | The user's separate contexts (work, personal, each client), with names, @handles and privacy. |
| `ask_docs` | Answers a question from the user's files with cited passages. |
| `search_files` | Finds files by name or content. |
| `get_file` | Reads one file's full text. |
| `list_files` | Lists the files in the context. |
| `query_table` | Exact counts, sums, filters and group-bys over one spreadsheet or CSV. |
| `search` | Same as `search_files`, in the deep-research shape. |
| `fetch` | Same as `get_file`, in the deep-research shape. |
| `shared_context` | Reads contexts other people shared with the user. |
| `suggest_update` | Files a new fact as a suggestion the user approves (the only write). |
| `account` | The user's plan, storage, and how fresh their clouds are (last and next check). |
| `info` | What UseMyContext is and what this connection can and cannot do. |

The tools show on the connector page after you press **Connect** and sign in.

## Install

1. In Perplexity, open **Plugins**, press **Add custom**, then **Import plugin or skill from GitHub**.
2. Paste `https://github.com/usemycontext/perplexity-plugin` and press **Import**.
3. Open the installed plugin, press **Connect** on the UseMyContext connector, and sign in with your
   email code.

No account yet? It is created when you sign in. The free UseMyContext plan is enough to try it.

Connecting needs a paid Perplexity plan (Pro or Max): on Perplexity's free plan the Connect button asks
you to upgrade. Skills need a Perplexity plan that includes Computer. In an organization, your admin must
allow custom plugins and connectors.

We have imported the plugin ourselves; we have not yet walked the sign-in end to end on a paid plan, so
tell us at hello@usemycontext.ai if anything stops you.

## Try it

> What am I working on this week, and what do my notes say about it?

## What it can and cannot do

- It reads your context, your files and the clouds you connected, read-only.
- New facts it learns are saved as suggestions you approve (setup answers on a new, empty context can save
  directly).
- It cannot change your files, your plan, your sharing or your settings. You do those at usemycontext.ai.

## Updating

Perplexity copies a plugin once at import. To get a newer version, open the plugin, choose **More
actions**, then replace it, or import the repo again.

## Files

```
plugin.json                     plugin name and description
mcp.json                        the UseMyContext connector (remote MCP)
skills/usemycontext/SKILL.md    when and how Perplexity should use it
```
