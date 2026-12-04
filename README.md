# JSON 编辑器

MyPaste extension `com.mypaste.json` (version `3.11.9`).

这个页面也列在 ⌘K 启动器里：输入 `>` 找到「JSON」即可打开。

只在正文是 JSON（含 JSONP 的 `回调名(JSON)` 调用）时出现的 JSON 编辑器：打开首先是格式化后的结果——带行号与语法高亮、可直接编辑；「树视图」把它画成可折叠的树，「原始数据」打开左右对照，再按一次打开的分栏回到结果。对照不再把页面撑宽，长行在栏内换行。美化、压缩、折叠、XML、TypeScript 与复制齐全；「保留转义」开关决定结果里 `\uXXXX` 与 `\/` 是否还原；粘贴 JSON、JSONP、URL 参数、XML 或 YAML 转换后写在右侧，认不出的文本也按它自己的语法上色。Prettier 内置于页面，不需要 Node，不联网，复制由宿主执行。在设置窗口里按 Cmd+D 把页面拆成独立窗口时，正在编辑的正文、当前的分栏与视图、折叠、转义与换行开关、筛选表达式，以及上一次的动作会一起过去；新窗口按同一份正文在本地重新算一遍结果，不请运行时重做。

同一个页面也是设置窗口里的 JSON 菜单页（`menus[]`）：没有条目时它开在编辑器上，从输入开始工作。菜单的 `panelShortcut`（`Ctrl+Alt+J`）是坞里的快捷键：在剪切坞聚焦、选中的是一段能认领的 JSON 或 JSONP 时按下，它打开 JSON 菜单自己的窗口——与直接打开 JSON 一级菜单（或 ⌘D 拆出的窗口）是同一个窗口——并把那条记录带进去；同一条记录再次按下时抬起既有窗口，换成另一条记录时窗口换成新的那一页。

Cmd+D detaches the menu into a window of its own, carrying the entry, the reading (result, tree or side-by-side), the fold, escape and wrap switches, the filter expression and the last action; the new window derives its result again from the same entry, locally, without asking the runtime. The menu's `panelShortcut` (`Ctrl+Alt+J`) is the dock chord: pressed while the clipboard dock holds focus on a JSON or JSONP entry, it opens the JSON menu's own window — the same window the JSON menu tab opens (and the one ⌘D detaches) — with that entry inside it. The same entry raises the window again; another entry replaces its page. The manifest's `surface.match` is also an eligibility gate (`minScore: 2`): the editor is offered for a body that starts with `{` or `[`, so plain prose, CSV and other text clips no longer see it in the picker or as the double-click default. The closed `jsonp: true` word additionally claims a `callback(JSON)` call by shape — the wrapper is transport, and the page only reads the inner value as JSON.

This repository is an independent copy extracted from the former `mypaste-code-extensions` monorepo at commit `2af6675ab1473c9e38146ea0b6da68256a293440`. It contains only this extension's tracked source files. The published `.mypaste-plugin` archives and marketplace index live in [`mypaste-extensions-catalog`](https://github.com/mypaste/mypaste-extensions-catalog).

The manifest speaks MyPaste plugin protocol v3. Installation, capability mediation, and content-digest verification are performed by the MyPaste desktop host.

## Files

- `mypaste.plugin.json`: package identity and capability declaration.
- `run.sh`, `src/`, `panel.html`, or `run`: package implementation.

## Build

```bash
bun install
bun run build
```

The generated `preview.html` is intentionally ignored; edit `src/preview.html` and `src/main.ts` instead.

## Third-party

The page bundles [Prettier](https://github.com/prettier/prettier) 3.6.2 (MIT,
Copyright © James Long and contributors) — its standalone build with the babel
and estree plugins — for JSON formatting. The license text sits in the head of
`src/preview.html`, because the generated page is the whole archive.

## 致谢

页面内置 Prettier 3.6.2 及其 babel、estree 插件（MIT）：https://github.com/prettier/prettier 。排版全在本地完成，不需要 Node。

窗口、主题与剪贴板由 MyPaste 宿主提供：https://github.com/mypaste 。

## License

MIT. See [LICENSE](LICENSE).
