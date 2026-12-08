## Installation & Usage

1. Copy `main.js`, `manifest.json` and `styles.css` into `<vault>/.obsidian/plugins/ob-office-hub/`.
2. Restart Obsidian, then enable **Office Hub** in Settings → Community plugins.
3. Click the briefcase icon in the left ribbon to open the panel, or right-click a `.md` / `.canvas` file and pick an item under "办公工具箱".

The panel buttons call commands from three companion plugins (Fixed Templates, Code Assist, Page Clipper). Install them so the buttons have something to run; if a plugin is missing the panel tells you which one to enable.

# 办公工具箱 Office Hub

Obsidian 的办公入口插件：左侧边栏一个按钮，右键菜单一个选项，把「模板 · 剪藏 · 代码」收进同一个面板。

## 功能

- **左侧 ribbon 按钮**：点击在右侧打开办公面板，面板可搜索过滤
- **`.md` 文件右键**：打开面板 / 新建日记 / 插入模板到本篇 / 剪藏剪贴板链接 / AI 解释选中代码
- **`.canvas` 文件右键**：把画布转成大纲笔记 / 新建项目笔记 / 剪藏剪贴板链接 / 打开面板
- **画布转大纲**：读取 canvas JSON，节点按「从上到下、从左到右」编号，连线整理成「A → B（标签）」，输出带 `type: 画布大纲` frontmatter 的 Markdown
- **面板四区块**：快速新建（10 类模板）、网页剪藏（粘贴网址即抓）、代码助手（片段/清洗/生成笔记/复制）、画布与模板工具

![面板总览](docs/screenshots/01-面板总览.png)

![.md 文件右键](docs/screenshots/02-md文件右键菜单.png)

![.canvas 文件右键](docs/screenshots/03-canvas文件右键菜单.png)

## 配套插件

本插件是入口层，面板里的按钮会调用这三个插件提供的命令，请一并安装：

| 插件 | 作用 |
| --- | --- |
| `ob-fixed-templates` | 10 类固定模板（日记/会议/项目/读书/代码/学习/排障/周报/灵感/剪藏） |
| `ob-code-assist` | 代码片段库、代码块工具条、清洗、AI 解释 |
| `ob-web-clipper` | 文章 / 知乎 / 论坛网页 → Markdown 剪藏 |

四个插件的完整源码与模板：[obsidian-office-toolkit](https://github.com/Like6666666666/obsidian-office-toolkit)

## 安装

手动安装：把 `main.js`、`manifest.json`、`styles.css` 放进 `<仓库>/.obsidian/plugins/ob-office-hub/`，重启 Obsidian，在「设置 → 第三方插件」里启用。

## 许可

MIT
