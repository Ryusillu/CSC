# CSC · Changsha City — 长沙说唱

一个关于长沙说唱（C-Block / SUP Music / 新世代）的资料性粉丝站。

**全站只使用 HTML + CSS + SVG，没有任何 JavaScript。**
弹窗、导航高亮、页面滚动锁定、问答折叠、走马灯，全部靠浏览器原生能力实现。

---

## 1. 文件结构

```
CSC/
├── index.html            # 页面结构（全部内容都在这里）
├── style.css             # 样式（按区块注释编号，1~19 节）
├── favicon.svg           # 站点图标（纯 SVG）
├── README.md
├── assets/               # 原始大图（JPG/PNG）
│   └── *.jpg / *.PNG     # 本地留档；页面实际引用的是 Cloudinary 上的 WebP
├── _backup/
│   ├── index.original.html   # 改造前的原始版本
│   └── style.original.css
```

> `_backup/` 只是保险，确认新版本没问题后可以删掉。

### 图片的存放方式（课程要求）

按老师的要求，图片统一走这样一条链路：

```
本地 JPG/PNG  →  转成 WebP  →  上传 Cloudinary  →  页面里写 https://res.cloudinary.com/…/xxx.webp
```

所以页面里**没有任何 `assets/…` 的图片路径**，`assets/` 只是原始素材的本地备份。
所有图片链接都在 `index.html` 里，以 `https://res.cloudinary.com/bok0xgti/image/upload/`
开头，共 15 张、44 处引用（含画廊里"点开看原图"的链接和 `og:image`）。

> 另有 2 处画面是**直接用手写的 SVG 画出来的**，不占图片、也不需要上传：
> 首屏右下角的「Changsha City」手写体签名 + 湘字印章，以及 MERCH 里那件 T 恤的效果图。
> 好处是随时能改颜色、放大不糊、文件只有几 KB。

想换成自己的 Cloudinary 账号，改 `index.html` 里这个前缀即可（或直接搜 `res.cloudinary.com` 全局替换）。

## 2. 本地预览

直接双击 `index.html` 即可，不需要服务器、不需要构建。
如果要部署：把 `index.html`、`style.css`、`favicon.svg` 一起上传到
GitHub Pages / Netlify / Vercel / 任意静态空间即可（`assets/` 只是本地素材备份，可选）。

> 注意：图片全部在 Cloudinary 上，所以**打开页面需要联网**；断网时卡片会显示为空白底色，
> 但布局不会塌（每张图都写了 `width` / `height` 和 `aspect-ratio`）。

## 3. 设计说明

所有颜色、字号、间距都集中在 `style.css` 顶部的 `:root` 里：

| 变量 | 用途 |
| --- | --- |
| `--ink` `--ink-2` `--ink-3` | 黑底、卡片底色、分隔层 |
| `--bone` `--bone-dim` `--ash` | 正文 / 次要文字 / 弱化信息 |
| `--red` `--gold` | 主强调色（红）/ 品牌色（金） |
| `--section-y` `--radius` | 区块上下留白 / 圆角 |

字体：Montserrat（拉丁文）+ 系统中文字体栈（PingFang / 微软雅黑）。
换主色只要改 `--red`、`--gold` 两个变量，全站跟着变。

样式表按顺序分成 19 节（tokens → reset → 组件 → 弹窗 → 响应式），
并且是 **移动端优先**：基础样式写给手机，`@media (min-width: …)` 只负责"加复杂度"。
这样就不会出现"桌面正常、手机错乱"的老问题。

## 4. 用到的纯 CSS 技巧

| 效果 | 实现方式 | 位置 |
| --- | --- | --- |
| 弹窗（曲单 / 成员 / 新闻 / 结算） | `:target` + `display:grid` | `.modal:target` |
| 点遮罩关闭弹窗 | 遮罩本身就是一条指向原区块的 `<a>` | `.modal-backdrop` |
| 弹窗打开时禁止背景滚动 | `body:has(.modal:target) { overflow: hidden }` | 第 18 节 |
| 导航高亮当前区块 | `body:has(#music:target) .nav-list a[href="#music"]` | 第 04 节 |
| 移动端也能用的导航 | 横向可滚动条 + `mask-image` 渐隐，不隐藏任何入口 | `.nav` |
| 问答折叠 | 原生 `<details>` / `<summary>` | 第 16 节 |
| 顶部走马灯 | 复制一份内容 + `translateX(-50%)` 循环 | `.ticker-track` |
| 纸张噪点 | 内联 SVG `feTurbulence` 做 data-URI 背景 | `body::before` |
| 撕裂纸边照片 | `clip-path: polygon(...)` | `.torn-frame` |
| 斜贴胶带 / 贴纸 | `transform: rotate()` + 半透明边框 | `.tape` `.hero-sticker` |
| 编号 / 年份等宽对齐 | `font-variant` 等宽字体栈 + `letter-spacing` | `.tl-year` `.pl-num` |

## 5. 无 JS 的取舍（需要知道）

1. **Esc 不能关弹窗**：键盘用户可 Tab 到 ✕ 或点遮罩关闭，但 Esc 键需要 JS 才能监听。
   （这是纯 CSS 方案唯一明显的妥协。）
2. **表单不会真的提交**：订阅框用 `action="mailto:…"`，点击会唤起邮件客户端。
   想真的收集邮箱，可换成 Formspree / Buttondown 的 `action` 地址，仍然不需要 JS。
3. **导航高亮依赖 `:has()`**：Chrome 105+ / Safari 15.4+ / Firefox 121+ 支持。
   旧浏览器只是少了高亮，功能不受影响。
4. **日历/筛选这类交互**做不了真正的状态管理，所以本站用"静态展示 + 分类锚点"代替。

## 6. 如何改内容

- **加一位成员**：复制一个 `.rapper-card`，改图片和文字；
  再在文件底部的弹窗区复制一个 `.modal`，id 和卡片 `href="#…"` 对上即可。
- **加一条新闻**：复制一个 `.news-card` + 对应的 `.modal`，日期用 `<time datetime="…">`。
- **换图**：先把 JPG/PNG 转成 WebP 并上传 Cloudinary，把返回的链接填进 `src`；
  同时把 `<img>` 上的 `width` / `height` 改成图片的**原始像素尺寸**，可以避免加载时页面跳动。
  版式比例由 CSS 的 `aspect-ratio` 控制（人像 5:7、封面 1:1、新闻 4:3），换什么尺寸的图都不会撑破布局。
- **改歌单**：`#playlist` 里的列表，每行一个 `<a class="pl-item">`，序号手动写在 `.pl-num`。

## 7. 还能继续做的事

- 中英切换（用 `<input type="radio">` + `:has()` 写一个纯 CSS 语言开关）
- 成员页的"上一首 / 下一首"（用兄弟选择器 + `:target` 可以做到）
- 用 `@scroll-timeline` / `animation-timeline: view()` 加入场动画（记得加 `@supports` 兜底）
- 把新闻和曲单抽成独立页面，做成多页站点
- 加 `sitemap.xml` 和一个 404 页面

## 8. 版权

本站为非官方粉丝项目，图片与音乐版权归原摄影师、艺人及厂牌所有。
所有歌曲链接都跳转到网易云音乐官方页面，本站不托管任何音频文件。

---

Built with HTML · CSS · SVG — no JavaScript.
