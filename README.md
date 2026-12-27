<p align="center">
  <img src="assets/icon.png" width="88" height="88" alt="Teal K on navy">
</p>

<h1 align="center">kvbu-theme</h1>

<p align="center">A dark theme for Orca · 深蓝黑色的 Orca 主题</p>
<p align="center">
  <a href="https://orca.dev/plugins/gkvbum/kvbu-theme">Orca Plugins</a> ·
  <a href="https://github.com/gkvbum/kvbu-theme/releases/latest">Releases</a> ·
  <a href="#中文说明">中文说明</a> ·
  <a href="LICENSE">MIT</a>
</p>

![Illustrated color preview of chat, the editor and the terminal](assets/preview.png)

## A shared background for chat and code

Switch from a conversation to a source file and the background stays deep navy. Your messages sit on lighter slate cards. Teal picks out links, strings and inline code. The optional terminal palette uses a slightly lighter background so you can spot the shell in a split view.

## Install

Requires Orca 1.4.246 or later. In **Settings → Plugins**, install `kvbu-theme` from `gkvbum`. You can also install directly from GitHub with the Orca CLI.

```sh
orca plugin install gkvbum/kvbu-theme
```

1. Open the plugin details and choose **kvbu-theme** for the app theme.
2. Choose **kvbu-theme** for the terminal if you want the matching ANSI palette.
3. To reproduce the preview, leave **Match terminal interface** off in chat appearance and use the app theme for the editor.

The preview is an illustration. Font family, font size and layout come from your Orca settings. The package contains only theme data and images. It requests no capabilities and runs no plugin code.

## 中文说明

聊天和代码编辑区使用同一片深蓝黑底色。消息气泡沿用卡片的灰蓝色，链接、字符串和行内代码用青色标出。终端背景稍亮，分屏时容易辨认。

在 Orca 1.4.246 或更高版本中，打开 **设置 → 插件**，搜索并安装 `gkvbum` 发布的 `kvbu-theme`，也可以使用上面的命令从 GitHub 安装。

- 在插件详情中点击应用主题 **kvbu-theme**。终端配色可以单独启用。
- 想让聊天区和编辑器底色一致，请关闭聊天外观里的「匹配终端界面」，并让编辑器跟随应用主题。
- 上图为配色示意。主题保留你的字体、字号和布局，不运行插件代码，也不申请额外权限。

## Palette · 配色

| Surface · 区域 | Color · 色值 |
| --- | --- |
| Editor and default chat · 编辑器与默认聊天背景 | `#10141C` |
| Cards and user messages · 卡片与消息气泡 | `#1A202B` |
| Terminal · 终端 | `#181D26` |
| Accent · 强调色 | `#64AEB3` |
| Secondary text · 辅助文字 | `#9FB1C7` |

Orca blends the dark chat canvas with the foreground. The app base is intentionally darker (`#030810`) to match the editor under the default blend.

## Credits

Adapted for Orca from [Azure by Dayle Rees](https://github.com/daylerees/colour-schemes). The original copyright notice and permission terms are included in [LICENSE](LICENSE).
