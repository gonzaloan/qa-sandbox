# QA Sandbox 🧪

A ready-to-use QA environment with Playwright, real browsers, and MCP servers for AI agents. It runs in a container, so you can't break your machine. If something goes wrong, throw it away and rebuild it.

[![Open in Dev Containers](https://img.shields.io/static/v1?label=Dev%20Containers&message=Open%20locally&color=blue&logo=visualstudiocode)](https://vscode.dev/redirect?url=vscode://ms-vscode-remote.remote-containers/cloneInVolume?url=https://github.com/gonzaloan/qa-sandbox)
[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/gonzaloan/qa-sandbox)

## What's inside

- **Playwright** with Chromium, Firefox and WebKit, already installed
- **Playwright MCP**, so an AI agent can drive the browser
- **Claude Code** CLI, with the MCP server already configured
- The **Playwright VS Code extension**, to run and debug tests with a click

## Before you start (one time only)

You need two things:

1. [Docker Desktop](https://www.docker.com/products/docker-desktop/), installed and running
2. [VS Code](https://code.visualstudio.com/) with the [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension

That's it. You don't need Node, Python or browsers on your machine.

> Don't want to install anything? Click the **Codespaces** button above and it runs in the cloud.

## Get going

1. Click the **Open locally** button above.
2. VS Code opens and builds the environment. The first build takes a few minutes, so grab a coffee ☕. After that it's fast.
3. Open a terminal in VS Code and run:

```bash
npm test
```

You should see the example test pass in all 3 browsers. 🎉

## Everyday commands

| What you want | Command |
|---|---|
| Run all tests | `npm test` |
| See the HTML report | `npm run report`, then open the **Playwright Report** port |
| Test your own app | `BASE_URL=http://host.docker.internal:3000 npm test` |
| Use an AI agent with a browser | `claude`, then ask something like *"open example.com and check the login form"* |

Write your tests in the `tests/` folder.

## Broke something? Reset it

Press `F1` and choose **Dev Containers: Rebuild Container**. You get a clean environment again, and your files in this repo are kept.

## Good to know

- To change the Playwright version, update it in **both** `.devcontainer/Dockerfile` and `package.json`.
- The MCP config lives in `.mcp.json` (Claude Code) and `.vscode/mcp.json` (Copilot).
- To reach an app running on your laptop, use `host.docker.internal` instead of `localhost`.

Happy testing! 🚀
