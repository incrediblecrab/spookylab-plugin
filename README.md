# Actions by Spooky Lab

Action prompts for the knowing ones.

[spookylab.ai](https://spookylab.ai) publishes reusable Markdown prompt files called actions. Each action is a procedure for one kind of work, such as removing the tells of generated prose, cleaning up code after a change, laying out an interface, checking the statistics behind a claim, writing a proof, or formatting citations.

This plugin adds two things to Claude.

- A connection to the spookylab MCP server at `https://spookylab.ai/mcp`, which lists, searches, and returns the actions.
- A skill that reads the catalog when a task would benefit from one of these procedures, fetches the one to three actions that fit, applies them, and tells you which ones it used.

The plugin holds no copy of any action. The actions live on spookylab.ai and reach Claude through the server, so Claude always reads the current text.

The server is public and read-only. It needs no account, sign-in, token, or API key.

See it at work in [a 32-second film](https://youtu.be/L2rs3rCTPUw), where an agent with the reverse-engineer action reads a compiled program and names its hidden save fields.

## Install in Claude Code

In a Claude Code session, add this repository as a marketplace, then install the plugin from it:

```text
/plugin marketplace add incrediblecrab/spookylab-plugin
/plugin install spookylab@spookylab
```

The second command opens the plugin's details, where you review what it adds and choose a scope. The same two steps from a shell are:

```bash
claude plugin marketplace add incrediblecrab/spookylab-plugin
claude plugin install spookylab@spookylab
```

After the install, `/mcp` shows the server as `plugin:spookylab:spookylab`, and the skill appears as `/spookylab:spookylab`.

## Use it

Ask for the work in plain words. When the task is one an action covers, Claude loads the skill, calls `list_actions`, picks the actions that fit, calls `get_actions`, and follows them. You can also name the actions yourself:

```text
Get the linting and testing actions from spookylab and follow them while you clean up this change.
```

An action is its author's set of defaults. Your own instructions and your project's rules come first. When an action says to commit, push, or change something else outside the conversation, Claude treats that step as a suggestion and confirms it with you before acting.

The server offers three tools, all read-only:

| Tool | What it returns |
| --- | --- |
| `list_actions` | The whole catalog, one line per action: slug, section, summary, and length in tokens |
| `search_actions` | Actions whose names, one-line summaries, For LLM lines, headings, and section text share words with a query |
| `get_actions` | The full text of one to five actions, named by slug |

Each action is also an MCP prompt that you can pick in a client that lists prompts. Two actions, `pen-tests` and `reverse-engineer`, are offered as prompts only, so `get_actions` does not return them.

## Use the server in other clients

The MCP server works without this plugin in any client that supports Streamable HTTP. The [setup page](https://spookylab.ai/mcp-and-plugins) has the steps for Claude on the web and desktop, ChatGPT, and coding agents. For Cline, see [llms-install.md](llms-install.md).

## What the plugin sends and what the server keeps

The plugin runs no code on your machine. It has no hooks, scripts, or executables. Its only network activity is the MCP connection to `https://spookylab.ai/mcp`.

A tool call sends the server the arguments Claude wrote for it: a search query, a section name, or a list of action slugs. The server does not store what you search for or which actions you fetch, and it has no accounts and sets no cookies.

To cap abuse, the server keeps two counters: requests per IP address, counted one minute at a time, and one daily total of calls from all callers together. Cloudflare, the site's host, processes each request and keeps its standard request logs, such as the IP address.

The [MCP server section of the privacy page](https://spookylab.ai/privacy#mcp-server) is the full statement. The server is free, has no service level, and is rate limited. The [terms on the same page](https://spookylab.ai/privacy#as-is) say what else can change.

## ChatGPT and Codex

`chatgpt/` is the same connection packaged for OpenAI's plugin directory, in the portable Agent Plugins format: `plugin.json` (the listing, review test cases, and release notes under `extensions.com.openai`), `mcp.json` (the one remote server, `https://spookylab.ai/mcp`, the address `.mcp.json` gives Claude), and `assets/` (the square icon). OpenAI takes it as a ZIP with `plugin.json` at the archive's root:

```bash
cd chatgpt && zip -r -X ../spookylab-chatgpt.zip plugin.json mcp.json assets
```

The ZIP is not committed. Upload it at https://platform.openai.com/plugins under a verified developer identity, then add the demo recording and domain verification in the dashboard.

## Gemini CLI

`gemini-extension.json` at the root makes this repository a Gemini CLI extension: the same server (`"type": "http"`, Streamable HTTP) and the same skill in `skills/`.

```bash
gemini extensions install https://github.com/incrediblecrab/spookylab-plugin
```
