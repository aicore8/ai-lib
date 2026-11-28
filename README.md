# ai-lib

The shared player UI (notifications, progress bar, prompts, menus, inputs, minigames) and the @aicore8/lib helpers for resources that do not bundle it: @ai-lib/init.lua (Lua) or @ai-lib/dist/client.js / server.js (JavaScript).

Part of [AI Core](https://aicore8.com): a TypeScript FiveM framework where every script is configured in one in-game admin panel, and ESX, QBCore and Qbox scripts run unchanged.

## Install

The [AI Core txAdmin recipe](https://github.com/aicore8/aicore-server) installs it with everything it needs. By hand: unzip `ai-lib.zip` from the [latest release](https://github.com/aicore8/ai-lib/releases/latest) into `resources/[ai]/` and add `ensure ai-lib` to `server.cfg`. The zip is built and ready, so no build tools are needed to run it; its source builds with `bun install && bun run build` in the folder. `ai-lib-runtime.zip` holds only the files the server runs, without the source.

Settings live in the in-game admin panel (`/aiadmin`), not in config files.

## Editor support (Lua)

Install [cfx-lua-ls](https://marketplace.visualstudio.com/items?itemName=tgiann.cfx-lua-ls) for VS Code or Cursor ([Open VSX](https://open-vsx.org/extension/tgiann/cfx-lua-ls) for VSCodium and Windsurf). With `shared_script '@ai-lib/init.lua'` in your manifest it knows `aiLib`:

- `aiLib.` lists only the modules your file's side can load, with their parameters and docs; reading a module of the other side is reported before it fails in game.
- `aiLib.cache.ped`, `playerId`, `serverId`, `vehicle` and `weapon` are suggested where a native call does the same work.
- Handlers of `aiLib.onClientEvent` and `aiLib.onClientCallback` take the sender first; client values used unchecked in money, item or permission calls are flagged.
- Callback names complete inside `aiLib.triggerServerCallback('` and jump to their handler, in Lua or TypeScript.

## Documentation

[aicore8.com/docs](https://aicore8.com/docs)

## Credits

AI Core learned from and builds on the open-source FiveM community (ESX, QBCore, Qbox, Overextended and many script authors): see [CREDITS.md](https://github.com/aicore8/aicore-server/blob/main/CREDITS.md).

## License

GPL-3.0-only.
