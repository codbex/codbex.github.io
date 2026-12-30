# Claude Plugin for Developers

The __codbex Developer__ plugin helps [Claude](https://claude.com) build business applications on the __codbex__ products. You describe the application in your own words, and Claude writes the `app.intent` file the platform generates it from, with the keys that really exist in the language.

## Install

In [Claude Code](https://code.claude.com/docs):

```
/plugin marketplace add codbex/claude-plugins
/plugin install codbex-developer@codbex-plugins
```

To update it after a new release of the products:

```
/plugin marketplace update codbex-plugins
```

The plugin is free and open source. It is developed at [codbex/claude-plugins](https://github.com/codbex/claude-plugins).

## What to ask

Claude picks the right skill by itself. Three requests to start with:

- **Write an application.** "Write an intent for a library: members, books, loans, and an approval for a loan longer than a month."
- **Offer its data to an AI assistant.** "Let an assistant answer questions about our tickets, without the internal notes."
- **Connect an assistant.** "Claude gets a 404 from my application's MCP address. What is wrong?"

It also changes an application that exists: open its project and say what should be different.

## From a description to a running application

1. Start [Atlas](/products/atlas), if you have no instance yet. Claude offers to do it with Docker, and does it only when you agree:

    ```bash
    docker run --rm -d --name codbex-atlas -p 127.0.0.1:8080:80 ghcr.io/codbex/codbex-atlas:latest
    ```

1. Describe the application to Claude. It writes `app.intent`, checks it against the running instance, corrects what the check reports, and tells you what carries each requirement.
1. Open the Web IDE at `http://localhost:8080`, create a project in the `Projects` view and put the `app.intent` in it, with every file Claude wrote beside it, such as a `.numbers` file for the numbers of the documents.
1. Open the file in the Intent Editor, look at the diagram, and press **Generate**.
1. Press **Publish**. The tables, the pages, the processes and the API are running.

::: info
The intent says what an application means. An algorithm, a conversation with another system or the exact look of a printed document stays outside it. Claude names each of these, and what to write by hand, instead of leaving it out.
:::

## What the plugin does with your data

It holds instructions alone. It runs no server, starts nothing by itself and sends no data anywhere. What you type to Claude, and the files Claude reads, are handled as in any other session with Claude.

## When something is wrong

| What happens | What to do |
| --- | --- |
| Claude says the file could not be checked | No instance is running, or it is at another address. Start one, or tell Claude the address |
| "unknown key" for a key Claude wrote | The instance is older than the version the plugin describes. Use a newer release, or tell Claude to leave out what the check refuses |
| The plugin is installed and Claude does not use it | Say that the application is built on codbex, or name the skill: `/codbex-developer:write-intent` |
| The skill itself is wrong | Open an [issue](https://github.com/codbex/claude-plugins/issues) with the request and what Claude wrote |

## Related

- [Tools for AI assistants](https://www.dirigible.io/help/develop/assistant-tools): what an application offers to an assistant
- [Connecting an assistant](https://www.dirigible.io/help/operate/assistants): turning the access on, the sign-in, the record of the calls
- [Intent specification](https://www.intentfile.org): the language itself
