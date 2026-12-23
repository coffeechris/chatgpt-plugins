# ChatGPT Plugins

A marketplace of plugins I develop for ChatGPT Web and Codex, based on workflows I use regularly.

See the [roadmap](ROADMAP.md) for future scope.

## Plugins

| Plugin | Description | Category | Status |
| --- | --- | --- | --- |
| [Tech Interview Practice](plugins/tech-interview-practice/README.md) | Coding interview practice with category-focused questions, requested hints, and post-session coaching. | Education & Research | Initial map and list references |

## Install

### Add the marketplace

In ChatGPT's Plugins settings, add a marketplace using this GitHub repository and set the Git ref to `main`:

```text
https://github.com/coffeechris/chatgpt-plugins
```

The marketplace catalog is in [`.agents/plugins/marketplace.json`](.agents/plugins/marketplace.json).

### To Install A Plugin

After adding the marketplace, open **Plugins** in ChatGPT or Codex. First select the plugin's category from the table above, then browse or search by plugin name. Open the plugin's details and install it. For **Tech Interview Practice**, select **Education & Research**, then browse or search for **Tech Interview Practice**.

Both ChatGPT and Codex are supported. See each plugin's README for setup and usage.

## Create a plugin

Use OpenAI's official **Plugin Creator** tooling. See [the development workflow](CONTRIBUTING.md) for scaffolding, review, and evals, and [AGENTS.md](AGENTS.md) for repository conventions.

For development, clone the repository and add the local folder as a marketplace to test your working changes.
