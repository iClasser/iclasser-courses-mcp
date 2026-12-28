# iClasser Courses MCP server

Connect an AI app to [iClasser](https://app.iclasser.com) and ask it to create and edit your courses, lessons, programs and AI assistants.

```
https://app.iclasser.com/api/mcp/courses
```

This is a hosted [Model Context Protocol](https://modelcontextprotocol.io) server (streamable HTTP). There is nothing to install. This repository describes it: the tools, their inputs and how to connect. It does not contain the server's source code.

## Connect

1. Add the URL above to your AI app as a custom connector or MCP server.
2. Sign in to iClasser when the app asks.
3. Check the app's name and account, then choose **Allow**.

You need an iClasser account. See [setup for each app](docs/connect.md), including apps that can't sign in.

## Try it

- "List my iClasser courses."
- "Create a course called Beginner Spanish with five modules."
- "Add a quiz at the end of the module on greetings."
- "Rewrite this lesson for ten-year-olds."
- "Send my course for review."

## Reference

| File | What it has |
| --- | --- |
| [docs/tools.md](docs/tools.md) | Every tool, its inputs and whether it reads, adds, changes or deletes |
| [docs/blocks.md](docs/blocks.md) | The kinds of lesson block, with examples |
| [docs/guide.md](docs/guide.md) | The instructions the server gives AI apps |
| [tools.json](tools.json) | Tools with full input schemas, for programs |
| [blocks.json](blocks.json) | Lesson blocks with full schemas, for programs |
| [server.json](server.json) | Server description in the MCP Registry format |
| [CHANGELOG.md](CHANGELOG.md) | What changed |

## Access and safety

- An app can only change what your account can edit.
- Changes are saved immediately, and learners see them in published courses.
- Apps can use the AI keys you saved in iClasser, but never see them.
- Disconnect an app at any time in [Settings](https://app.iclasser.com/d/settings), under **AI apps (MCP)**.

## Questions and problems

[Open an issue](https://github.com/iClasser/iclasser-courses-mcp/issues) about the tools or these docs. Issues are public, so leave out keys, student information and private course content. For help with your account, use [iClasser support](https://app.iclasser.com/d/support). For security problems, see [SECURITY.md](SECURITY.md).

The reference files are generated from the server, so please send changes to them as issues, not pull requests.

[Documentation](https://app.iclasser.com/docs/api/mcp) · [Privacy](https://app.iclasser.com/legal/privacy) · [Terms](https://app.iclasser.com/legal/terms)
