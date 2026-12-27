# MonkeyGG2

[English](README.md) · 简体中文

![MonkeyGG2](imgs/icon-256-256.png)

来自 [MonkeyGG2](https://github.com/MonkeyGG2/monkeygg2.github.io) 的可定制浏览器游戏目录。上游介绍包含超过 150 款游戏，本分支实际内容取决于配置和资源。仅使用和分发具有授权的游戏/素材，遵守设备和网络政策；网站代码许可证并不自动授予第三方游戏版权。

## 本地运行

网站使用静态 HTML/JavaScript/CSS。建议运行本地静态服务器，而非直接打开 HTML 文件。

```bash
git clone https://github.com/NornsInteractive/monkeygg2.github.io.git
cd monkeygg2.github.io
npx live-server --host=127.0.0.1
```

打开终端显示的网址，按名称或分类查找游戏。主题设置包括背景动画、背景色、块、按钮、游戏区、悬停、滚动条及文字颜色。错误配置可重置；清理站点数据也会删除其他本地偏好。

项目包含自定义快捷键、标签页外观与可选代理功能。只能按设备/网络政策使用，审查配置并关闭不适合当前环境的功能。不要执行来源不明的自定义 JavaScript，也不要借此规避监控、网络限制或访问控制。

## 游戏目录维护

`config.jsonc` 保存游戏目录和站点配置，每个游戏名对应：

- `path`：相对于 `games/` 的路径
- `aliases`：用于搜索的别名
- `categories`：分类名称

只添加获得授权的游戏文件。使用添加助手时按字母数字顺序排列条目；不要手工改动生成的 `js/config.js`。

```bash
npm install
npm run add-game
# 如添加时选择稍后重建：
node build-config.js
```

上游脚本也支持 Bun（`bun add-game-entry.js`、`bun build-config.js`）。配置中的主题标准仍未实现。可选代理位于 `config`，纯静态游戏站建议关闭；任何第三方接入前核查安全与隐私。

## 自行托管

在授权账户中使用 GitHub Pages、Codeberg Pages 发布仓库根目录，或选择 [Vercel](https://vercel.com/)、[Netlify](https://www.netlify.com/) 等静态托管。已生成的静态资源无需服务端构建。测试所选托管的路径和资源，不保证原上游所有一键部署链接/外部服务持续可用；先预览后正式发布。

## 致谢与许可

原始项目及社区：[GitHub](https://github.com/MonkeyGG2/monkeygg2.github.io) · [Codeberg](https://codeberg.org/MonkeyGG2/pages) · [Discord](https://discord.com/invite/yPYyZ78qCB)。相关上游项目：[VioletGG2](https://github.com/MonkeyGG2/VioletGG2)。

代码采用 [WTFPL 许可证](LICENSE)，第三方内容另行遵守其自身授权。
