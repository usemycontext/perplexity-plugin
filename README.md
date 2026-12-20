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

## Install

1. In Perplexity, open **Plugins**, press **Add custom**, then **Import plugin or skill from GitHub**.
2. Paste `https://github.com/usemycontext/perplexity-plugin` and press **Import**.
3. Open the installed plugin, press **Connect** on the UseMyContext connector, and sign in with your
   email code.

No account yet? It is created when you sign in. The free plan is enough to try it.

Skills need a Perplexity plan that includes Computer. In an organization, your admin must allow custom
plugins and connectors.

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
