---
name: read-dynamic-webpage
description: Use when the user shares a link to a page that plain fetching can't read properly — needs login/session state, content is collapsed by default, or images are thumbnails that must be opened/zoomed to see clearly (e.g. an internal PM/wiki workitem, an admin dashboard, a design/prototype viewer). NOT for plain public static pages — use WebFetch for those. Covers login, expanding collapsed content, zooming into inline images, and reading them via screenshot. Accepts the target URL and an optional Playwright output directory as arguments.
---

# Read Dynamic Webpage

这个 skill 用于**普通 WebFetch 读不出内容的网页**：需要登录态才能访问、正文默认折叠、图片是缩略图需要点开/放大才能看清。典型场景是内部系统的详情页（项目管理工具的需求/工单详情、后台管理页面、原型/设计稿查看器等）。

如果页面是公开的静态页面（不需要登录、内容不折叠、没有需要放大的图），直接用 `WebFetch` 工具就够了，不需要走这个 skill——启动浏览器成本更高，没必要。

这个 skill 依赖 **Playwright MCP**（实际的浏览器操作能力）+ **本文件**（固定的操作顺序，避免每次重新摸索走弯路）。两者都要有：MCP server 只装一次即可长期复用，这个 skill 文件负责保证每次调用的步骤一致。

目标站点的域名、页面结构可能因站点而异（甚至同一站点以后换域名），所以链接不要硬编码在 skill 里，而是作为入参传入；下面步骤里提到的"展开更多""图片查看器"等 UI 元素名称也只是常见情况的示例，实际页面上的文案/交互可能不同，按实际页面调整，不要死抠字面匹配。

## 只读边界（硬性规则）

这个 skill 的目的是**阅读**页面内容，不是操作页面。只允许点击纯展示性的交互：展开/折叠入口、图片缩略图、图片查看器的缩放/翻页/关闭按钮。

**禁止点击任何会改变数据或触发业务流程的元素**——提交、审核、通过、驳回、删除、编辑、保存、发送、确认（涉及状态变更的那种）等按钮，哪怕是为了"看看详情"也不要点。如果不确定某个按钮点了会不会有副作用，当作有副作用处理，跳过它，需要的话向用户说明"这里有个 XX 按钮，可能会改变状态，没有点击，需要的话请手动操作"。

## 入参格式

调用方式：`/read-dynamic-webpage <url> [--output-dir <path>]`（或通过 `Skill` 工具的 `args` 传同样的字符串）。

```
<url>                      必填。目标页面链接
--output-dir <path>        可选。Playwright MCP 本次应该把自动命名的产物（截图、控制台日志等）写到哪。
                            路径里有空格就用引号包起来，例如 --output-dir "C:\Users\me\My Folder"。
                            不传这个参数 → 完全不动 MCP 配置，用 Playwright 当前已经在用的输出位置
                            （从没配置过的话，就是 Playwright 自己的默认行为：当前工作目录下的 .playwright-mcp/）。
                            .gitignore 不归这个 skill 管，用户自己处理。
```

解析规则：按空格切分 `args`；第一个以 `http://` 或 `https://` 开头的 token 是 `url`；如果出现 `--output-dir`，取紧跟着的下一个 token（如果被引号包住，取引号内完整内容，哪怕里面有空格）作为 `output-dir`。没有解析到 `url` 就向用户要链接，不要瞎猜。

## 步骤

### 1. 核对 / 校正 Playwright MCP 的输出目录配置

先看当前配置：

```bash
claude mcp list
```

会列出若干行，形如 `<server名> : <启动命令> - ✔ Connected`。**不要假设 server 名字叫 `playwright`**——用户可能起了别的名字。找命令内容里包含 `@playwright/mcp` 的那一行，从这行文本里读出当前是否带 `--output-dir`、带的话值是什么；后面步骤里提到的 `claude mcp remove playwright` / `claude mcp add playwright` 里的 `playwright` 也要替换成实际找到的 server 名。如果找不到任何一行包含 `@playwright/mcp`，按"没有配置过 playwright MCP"处理。

按入参是否带 `--output-dir` 分三种情况：

- **没有配置过 playwright MCP，且本次也没传 `--output-dir`**
  → 用 `-s user`（全局 scope）装一次，否则默认是 local scope（只对当前项目生效），下次换个项目又要重装一遍；`--user-data-dir` 持久化登录用，固定用同一个目录，不要每次换：
  ```bash
  claude mcp add playwright -s user -- npx -y @playwright/mcp@latest --user-data-dir "<HOME>/.claude/playwright-profile"
  ```
  这样 Playwright 用自己的默认输出位置（当前工作目录下 `.playwright-mcp/`），且所有项目共用这一份配置。装完**必须重启 Claude Code 会话**才会生效——新 MCP server 配置只在会话启动时加载。重启后提示用户重新发起这次调用，本次到此为止，不要继续往下走。

- **本次没传 `--output-dir`，但已经配置过 playwright MCP（不管之前有没有带 `--output-dir`）**
  → 什么都不用改，直接跳到第 2 步。这就是"不指定就按 Playwright 当前的默认来"。

- **本次传了 `--output-dir <path>`**
  → 和当前配置里的 `--output-dir` 值比较（没配置过等同于"值不同"）：
  - 值一样 → 不用动，跳到第 2 步。
  - 值不同或之前没配置过 → 重新配置，**必须保留原来的 scope（local/user，用 `claude mcp get playwright` 确认）和 `--user-data-dir`**（scope 不对会在错误的地方生成一份新配置、登录态丢失则要重新登录）：
    ```bash
    claude mcp remove playwright -s <原 scope>
    claude mcp add playwright -s <原 scope> -- npx -y @playwright/mcp@latest --user-data-dir "<同一个持久化 profile 路径>" --output-dir "<入参里的 path>"
    ```
    改完**必须重启 Claude Code 会话**。重启后明确告诉用户："输出目录已更新为 `<path>`，请重新发起 `/read-dynamic-webpage <url> --output-dir <path>`"，本次到此为止，不要在旧连接上继续调用浏览器工具（会打在没重启前的旧进程上）。

不要为了"保险"就每次都重新配置一遍——只有值真的需要变时才重配，否则白白打断任务逼用户重启。

### 2. 确认 Playwright MCP 已连接

```bash
claude mcp list
```

看到 `playwright: ... ✔ Connected` 才能继续。

### 3. 打开链接

```
browser_navigate(url: "<入参里解析出的 url>")
```

如果跳转后的页面域名和目标链接域名不一致（例如跳到某个 SSO/统一认证域名），大概率是需要登录：告知用户"需要在打开的浏览器窗口里手动登录一次"，等用户确认登录完成后，重新 `browser_navigate` 回同一个原始链接（不要假设登录后会自动跳回原页面）。登录态会持久化在 `--user-data-dir` 指定的目录里，同一台机器以后不用重复登录。

### 4. 读正文文字

调用 `browser_snapshot()` 拿无障碍树。如果正文默认只展开一部分，附近通常会有类似「展开更多」「Show more」「...」的入口——**必须先点开它**，否则大段内容（表格、列表等）读不到：

```
browser_click(target: "<展开更多的 ref>")
```

点开后再次 `browser_snapshot()`，这次应该能拿到完整正文。图片在 snapshot 里只会显示成 `img "image.png"` 之类的占位，不包含像素内容——这是正常的，文字部分到这步已经读完整了。

### 5. 看清每一张图

snapshot 里图片占位符的顺序就是图片在正文里出现的顺序。**图片数量较多时先通读一遍 snapshot，判断哪些图对理解内容是关键的（示例截图、流程图、原型图等），只精读这些；纯装饰性或重复性的图可以跳过**，避免不分青红皂白地全部点开截图，浪费时间和 token。

对每张需要看清楚的图：

1. 点击该图片（用 snapshot 里对应 `img` 的 `ref`）——通常会弹出一个图片查看器（带缩放、左右翻页，常见右下角显示 `n / 总数`）。
2. **直接截图查看，不要先在无障碍树里找缩放按钮反复试**：
   ```
   browser_take_screenshot()   // 不传 filename
   ```
   然后用 `Read` 工具读这张截图（路径在工具返回结果里）。默认缩放通常已经够清楚；糊看不清时，才点弹窗里的放大镜图标再截一次。
3. **截图糊、或内容被裁切看不全（常见于长表单/长图）**：优先尝试把浏览器视口调大，而不是在弹窗内部找滚动条硬滚：
   ```
   browser_resize(width: 1600, height: 1200)
   ```
   调大后再截一次图，通常就能一次性看清更多内容。确实还有内容在视口外时，才考虑用 `browser_evaluate` 滚动查看器内部容器。
4. **翻页看下一张**：图片查看器的左右箭头常是圆形悬浮按钮，不在无障碍树的可点击元素里（`browser_click` 可能点不中、点到别的元素）。更可靠的方式是用坐标点击：
   ```
   browser_run_code_unsafe(code: "async (page) => { await page.mouse.click(X, Y); }")
   ```
   X/Y 按当前截图里箭头的实际像素位置来定，不同窗口尺寸/缩放下坐标会变，别死记一组数字。
5. 看完关闭查看器，或直接继续下一步操作。

**非图片附件（PDF 等文档预览）**：如果正文里嵌的是文档预览框而不是图片，截图通常只能看到一个图标或占位符，读不到实际内容。优先找下载链接把文件下载下来用文本方式读取，而不是反复截图。

**关于截图落盘位置**：这一步不传 `filename` 参数，文件会自动写到当前 Playwright MCP 配置的输出目录（第 1 步校正过的那个位置，或 Playwright 自己的默认位置）。**绝对不要手动指定 `filename`**——一旦指定，文件会被写到当前工作目录（也就是项目根目录），完全绕开第 1 步配置的输出目录。

### 6. 收尾

把读到的内容结构化地讲给用户（按页面实际结构组织，比如背景/需求内容/字段表/状态流转/权限规则，或其他页面对应的分类）。图片内容用文字描述其关键信息，不需要把截图本身发给用户，除非用户明确要看原图。不主动清理截图文件，也不主动修改 `.gitignore`——这两件事用户自己处理。

## 常见坑（踩过的弯路，不要重复）

- **截图指定了 `filename`** → 文件写进当前工作目录（项目根目录），绕开了第 1 步配置的输出目录。改正：不传 `filename`。
- **以为点开大图就能"看见"** → 点开大图只是让图片在 DOM 里变大/变清晰，agent 依然要截图才能读取像素内容；snapshot（无障碍树）永远不包含图片像素。
- **用 `browser_click` 点图片查看器的翻页箭头** → 这些常是悬浮圆形按钮，不在可交互元素的 ref 列表里，点了可能点到别的元素（比如"复制链接"按钮）。改正：用 `browser_run_code_unsafe` + 鼠标坐标点击。
- **跳过"展开更多"类的折叠入口直接读 snapshot** → 需求正文大段内容（字段表、规则列表）会缺失。
- **改了 MCP 的 `--output-dir`/`--user-data-dir` 等启动参数后，以为当前会话立刻生效** → MCP server 是独立子进程，启动参数变更必须重启 Claude Code 会话才会被读取；改之前先判断是否真的需要改（和当前配置比较），避免无意义的重启打断任务。
- **重配 MCP 时漏带原来的 `--user-data-dir`** → 登录态跟着丢失，下次又要重新登录。
- **想当然假设链接域名/登录域名不会变** → 域名写死在 skill 里以后容易失效；判断"是否需要登录"用"跳转后域名是否偏离目标链接域名"这个通用逻辑，别硬编码具体域名。
- **为了"看清楚"点了提交/审核/删除类按钮** → 这个 skill 只负责阅读，不负责操作；任何有副作用的按钮一律不点，参见上面「只读边界」。
- **截图被裁切/看不全就在弹窗里找滚动条硬滚** → 优先试 `browser_resize` 放大视口再截图，通常比在弹窗内部滚动更快、更不容易漏内容。
- **假设 playwright MCP server 一定叫 `playwright`** → 用户可能自定义了名字；按命令内容（是否包含 `@playwright/mcp`）识别，别死认名字。
- **首次安装时用默认 scope（local）** → local scope 只对当前项目生效，换个项目目录又要重装一遍。首次安装应优先用 `-s user`（全局），一次安装所有项目都能用；后续如需改配置（如 `--output-dir`），用 `claude mcp get playwright` 确认原来的 scope 再用同一 scope 改，避免 local/user 两份配置并存导致混乱。
- **图片一多就无脑全部点开截图** → 先通读 snapshot 判断哪些图是关键信息，只精读相关的，其余跳过。
