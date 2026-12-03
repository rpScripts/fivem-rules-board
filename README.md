# rules_board

A small standalone FiveM resource: `/rules` opens your server rules in an NUI panel. No framework, database or account needed.

- Edit the rules in `config.lua` (`Config.Rules`) and the labels in `locales/en.lua`.
- Players close the panel with Escape or the Close button. NUI focus is released on close and when the resource stops.
- Display only: it does not record rule acceptance, enforce rules or manage permissions.

## Install

1. Put this folder at `resources/[local]/rules_board/` so the manifest is at `resources/[local]/rules_board/fxmanifest.lua`.
2. If another resource already uses `/rules`, change `Config.Command`.
3. Add to `server.cfg` and restart:

   ```
   ensure rules_board
   ```

4. Join, run `/rules`, close with the button and with Escape, and check the F8 and server consoles for errors.

`Config.Theme.name` takes `blue`, `red`, `green`, `orange`, `purple` or a CSS colour. `Config.Layout.panel.anchor` takes `top`, `bottom`, `left`, `right` combinations (for example `top-right`) or `center`, with `x`/`y` offsets in percent.

Download page and browser preview: https://rpscripts.net/free-fivem-rules-script/

## License

MIT, see [LICENSE](LICENSE). Made by the RPScripts team.
