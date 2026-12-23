# Plugins

Plugins add small features to WebSpeak3: a dice roller, a notepad, chat helpers. Each plugin is one `.js` file.

## Installing a plugin

1. Open **Options → Addons**.
2. Click **Plugin Store** and pick one, or use **Load from file** for a file you have.
3. Before installing, WebSpeak3 shows what the plugin is allowed to do. Only install it if that makes sense for what it claims to do.

Plugins from the store have been reviewed. Plugins loaded from a file haven't, so only load files from people you trust.

Under **Options → Addons** you can switch each plugin off, open its window or remove it. Removing a plugin also deletes the data it saved.

When a plugin from the store gets a new version, WebSpeak3 tells you once and shows an **Update** button next to it.

### What a plugin can and can't do

A plugin runs isolated from the rest of the page. It can't reach the internet, can't see your identities, passwords or settings, and can't change the WebSpeak3 interface. It can only do what you allowed when you installed it:

| Permission | What it means |
|---|---|
| Read chat and pokes | It sees chat messages and pokes in the server tab you have open. |
| Send chat messages | It can write in chat as you (at most 5 messages per 10 seconds). |
| Show notices | It can show a small notice, or a system notification while WebSpeak3 is in the background. |
| Show its own window | It gets a small window in the bottom right corner and may add one button to the toolbar. |

Plugins only see the server tab that is currently active.

## Starter plugins

- **Dice**: write `!roll`, `!roll 2d6` or `!roll d20+3` in any chat. It only answers your own rolls, so a channel full of people with the plugin still gives one answer.
- **Notes**: a small notepad window with one note per server. Open it with the 📝 button in the toolbar. The notes stay in your browser.

## Writing your own

A plugin starts with a header:

```js
// ==WebSpeak3Plugin==
// @name        My plugin
// @version     1.0
// @author      Your name
// @description One sentence about what it does.
// @permissions chat.read, chat.send
// ==/WebSpeak3Plugin==

ws3.on("chat", ({ message, self, target, clientId }) => {
  if (self && message === "!hello") ws3.sendChat(target === "private" ? clientId : target, "Hello!");
});
```

Permission names are `chat.read`, `chat.send`, `notify` and `panel`. Everything goes through the `ws3` object: chat and poke events, `sendChat`, `notify`, a `panel` window made of simple HTML, a toolbar `button` that can open it, and a small `storage` (100 KB per plugin).

The full reference is in the [developer guide](https://github.com/WebSpeak3/webspeak3/blob/main/docs/plugins.md). The [dice](https://github.com/WebSpeak3/webspeak3/blob/main/plugins/dice.js) and [notes](https://github.com/WebSpeak3/webspeak3/blob/main/plugins/notes.js) plugins are short examples to start from.

While you work on it, use **Load from file**. Loading the same name and author again replaces the old copy.

## Submitting to the store

In the Plugin Store, open **Submit a plugin** and upload your `.js` file. It shows up once it has been reviewed. For an update, raise `@version` and submit again. The new version replaces the old one once it's approved.

## Self-hosting

The plugin store is part of the Design Store and uses the same settings. See [Configuration & Environment Variables](Configuration-and-Environment-Variables#design-store-your-own-catalog).
