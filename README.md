# MonkeyGG2

English · [简体中文](README.zh-CN.md)

![MonkeyGG2](imgs/icon-256-256.png)

A customizable browser game catalogue from [MonkeyGG2](https://github.com/MonkeyGG2/monkeygg2.github.io). The upstream project advertises over 150 games; the actual catalogue depends on this checkout's configuration and assets. Use and distribute only games/assets you have permission to access, and respect device/network policies. The site license does not grant rights to third-party games.

## Run locally

The website is static HTML/JavaScript/CSS. Use an ordinary local static server rather than opening individual files directly.

```bash
git clone https://github.com/NornsInteractive/monkeygg2.github.io.git
cd monkeygg2.github.io
npx live-server --host=127.0.0.1
```

Open the URL displayed, search by title or category, and choose a game. Theme settings include animation, background, blocks, buttons, game tiles, hover, scrollbar/track and font colors. Reset problematic preferences; clearing site data also removes other locally saved preferences.

The project includes custom shortcuts, tab appearance and optional proxy functionality. Only use them in accordance with your own device/network policies; review configuration and disable features not appropriate to an environment. Never execute unfamiliar custom JavaScript or use the site to evade monitoring, restrictions or access controls.

## Catalogue maintenance

`config.jsonc` contains the game catalogue/configuration, with each game name mapping to an object:

- `path`: relative to `games/`
- `aliases`: alternative search names
- `categories`: category names

Only add licensed, authorized game files. Keep names alphanumerically sorted when using the add-entry helper; avoid modifying generated `js/config.js` by hand.

```bash
npm install
npm run add-game
# If prompted to defer rebuilding:
node build-config.js
```

The upstream scripts also document Bun (`bun add-game-entry.js`, `bun build-config.js`). Themes in config are not yet standardized. The optional proxy configuration is under `config`; disable it for a simple static game catalogue. Review third-party systems and privacy before any optional integration.

## Host your own copy

For authorized static hosting, configure GitHub Pages or Codeberg Pages to serve the repository root, or select a static service such as [Vercel](https://vercel.com/) or [Netlify](https://www.netlify.com/). No server-side build is required for generated static assets. Test all paths and resources on the selected host; do not assume all upstream deployment links or external services remain available. Use a separate preview before publishing changes.

## Credits

Original source and community: [GitHub](https://github.com/MonkeyGG2/monkeygg2.github.io) · [Codeberg](https://codeberg.org/MonkeyGG2/pages) · [Discord](https://discord.com/invite/yPYyZ78qCB). Related upstream project: [VioletGG2](https://github.com/MonkeyGG2/VioletGG2).

Distributed under the [WTFPL license](LICENSE), subject to the separate rights of any third-party content.
