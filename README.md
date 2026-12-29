# pi-web 配置：主题 + 渲染脚本

给 [pi-web](https://ygncode.github.io/pi-web/) 用的两个文件，解决渲染和颜色问题。

## 文件

| 文件 | 作用 |
| --- | --- |
| `catppuccin-mocha.css` | Catppuccin Mocha 主题（配色，并把聊天列宽设为 1400px、输入框高度设为 40px） |
| `pi-web-math-mermaid.user.js` | 用户脚本：让聊天里的 LaTeX 公式和 Mermaid 流程图正常渲染；外链在新标签页打开。**必须导入脚本猫或篡改猴才能使用** |

## 主题

把 `catppuccin-mocha.css` 放到 `~/.pi/agent/pi-web/themes/`，打开 pi-web **设置 → 外观 → 主题** 选 `Catppuccin Mocha`（或刷新页面后在主题列表里选）。

## 渲染脚本

脚本里内联了 KaTeX 0.16.47 和 mermaid 10.9.3，运行时不联网。

1. 打开脚本猫（ScriptCat）或篡改猴（Tampermonkey）的管理面板
2. 新建脚本，把 `pi-web-math-mermaid.user.js` 全文粘贴进去，保存
3. 刷新 pi-web 页面

脚本匹配的地址是 `http://127.0.0.1:31415/*` 和 `http://localhost:31415/*`。如果 pi-web 换了端口，改脚本开头 `@match` 那两行。

## 许可证

MIT，见 `LICENSE`。
