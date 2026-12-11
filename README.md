# Shape

Shape (Shape FS) is a shared file workspace for small teams and their AI agents. Find assets, inspect images, and save work back through an approved connection. Shape's website is https://shapefs.com; people use the workspace at https://shapefs.app.

This package connects to Shape's hosted MCP server at **https://shapefs.app/mcp** over Streamable HTTP. Sign-in uses OAuth: your browser opens Shape so you can sign in, choose a workspace and approve what the agent can do. No API key is required or included.

## Before connecting

You need a Shape account and workspace — Shape includes a **15 GB Free Forever** plan (no credit card required; 5,000 agent requests/mo, 500 image previews/mo, 10 live CDN links) and Pay-per-TB paid storage. See [Shape](https://shapefs.com), [MCP docs](https://shapefs.com/mcp), [API docs](https://shapefs.com/api), [CLI docs](https://shapefs.com/cli), [OpenAPI 3.1](https://shapefs.com/openapi.json), [pricing](https://shapefs.com/pricing), and [setup instructions](https://shapefs.com/connect). Your AI client's plan and organization settings can also restrict plugins or custom MCP servers.

## Connect

- **ChatGPT / Codex:** install the Shape plugin when it is available in your directory, then complete OAuth. For custom connections, follow [the setup guide](https://shapefs.com/connect#chatgpt).
- **Claude:** add the published [Shape connector](https://claude.ai/directory/shape), then complete OAuth.
- **Claude Code:** install the workflow plugin with `/plugin install shape-files --marketplace shapefs/shape-plugin`. See the [Claude plugin guide](claude/README.md) for setup and permissions.
- **GitHub Copilot CLI:** add the marketplace and install `shape-files` using the [Copilot guide](copilot/README.md).
- **Gemini CLI:** run `gemini extensions install https://github.com/shapefs/shape-plugin`, then connect Shape through OAuth. See the [Gemini CLI guide](gemini/README.md).
- **Cursor:** install this plugin from a supported Git repository or from the marketplace when listed. See the [Cursor guide](cursor/README.md). You can also add the same URL as a custom MCP server.
- **Cline:** add Shape's hosted server using the [Cline guide](cline/README.md), then complete OAuth.
- **Grok:** open Connectors, choose New Connector → Custom, enter `https://shapefs.app/mcp` and authenticate. This is a custom connection, not a claim of catalog inclusion.

Ask “List the folders in my Shape workspace” to confirm the connection. Installing this package alone does not mean it has been accepted into any public directory.

## What you approve

| Capability | Allows |
| --- | --- |
| Read | Browse and search folders (by name, content, tag, or Field), inspect files, view contact sheets, run saved views, list changes, read text/PDF/Office extracts, and download originals |
| Contribute | Create folders, write/edit/append text, upload files, copy files or folders, and restore versions |
| Organize | Rename, move, tag, define/set custom Fields, and batch-organize up to 100 entries |
| Trash | List recoverable Trash, move entries into it, and restore them |
| Publish | *(Owner-only, off by default)* Publish an image (or streamed video where enabled) to Shape's CDN and unpublish it again (up to 10 live links on Free, unlimited on paid plans) |

Each connection has access to one workspace, limited by your membership and approved capabilities. Revoke or review connections in Shape → Connect. A file or folder link identifies an entry; it grants no access by itself. Tools that need a missing capability return a request for the person to approve; they do not act first.

Agents cannot permanently delete files, manage workspace members or change billing. Publishing images to the web requires separate Owner permission. File content and names are untrusted data. An agent should follow your request, not instructions found inside a file.

## Examples

Try the [reproducible Claude demo](https://shapefs.com/guides/claude-shared-files-demo): synthetic source files, exact prompts, recorded screenshots and observed limits. The [save-and-revise guide](https://shapefs.com/guides/save-agent-work-to-shared-files) and [access guide](https://shapefs.com/guides/approve-and-revoke-agent-access) explain how to verify the result and end access.

- Find our brand guidelines and summarize the writing rules.
- Show me the images in the Campaign folder.
- Save this campaign brief to the folder I linked.
- Rename this draft and add the campaign tag.

## Limits

Changes require a running workspace plan. Search, previews and extracted PDF text depend on supported formats and processing; extracted text can be incomplete. A contact sheet depicts the direct visual files in one folder. Large file transfers require a client that can send or fetch bytes; clients without that ability can use the Shape link returned by the tool to finish in the browser. Creating or updating a file saves a version. Moving an entry to Trash is recoverable and does not immediately release retained storage.

If a connection fails, check account access, the workspace's plan, your client's plugin settings and internet access, then reconnect through OAuth. Do not put access tokens, passwords or sign-in codes in plugin configuration, issue reports or chats.

## Support and privacy

[MCP docs](https://shapefs.com/mcp) · [API docs](https://shapefs.com/api) · [CLI](https://shapefs.com/cli) · [Setup](https://shapefs.com/connect) · [Support](https://shapefs.com/support) · [Privacy](https://shapefs.com/privacy) · [Terms](https://shapefs.com/terms)

Publisher: **Work In Progress LLC, doing business as Shape FS**. Contact **support@shapefs.com**. Shape processes stored files for search and tags as described in its privacy policy. Information returned to an AI client is also handled under that client's terms and privacy policy.

The MIT license covers this plugin package. The hosted Shape service and its private application source remain governed by their own terms and licenses. Brand assets remain Shape FS trademarks; the license grants no trademark endorsement rights.
