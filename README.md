# Xingshuo Zhang (张星烁) — Personal Homepage

零构建、零 JS 的极简个人主页，推到 GitHub Pages 后直接在网页上编辑 HTML / CSS 即可即时生效。

## 文件结构

```text
personal-homepage/
├── index.html          # 英文主站（直接改文字、加论文、改链接）
├── zh.html             # 中文版（与英文版结构一一对应）
├── style.css           # 全部样式（顶部 :root 集中管理蓝/橙色值、字体和栏宽）
└── assets/
    ├── avatar.jpg      # 个人照片
    ├── frog.png        # 个人大嘴蓝蛙图标（Favicon + 名字旁标识）
    └── Xingshuo_Zhang_CV_ZH.pdf
```

## 日常怎么自己微调

- **改文案 / 加论文 / 加动态**：在 GitHub 仓库里点开 `index.html` 或 `zh.html`，点右上角编辑（铅笔图标）直接改文本并 Commit，约 1 分钟后线上自动更新。
- **调蓝橙配色 / 栏宽 / 字体**：改 `style.css` 最上面 `:root` 里的 `--blue`、`--orange`、`--max-width` 即可。
- **想默认打开是中文**：把 `zh.html` 和 `index.html` 互换文件名（并互换两页里的语言切换链接）。

## 本地预览

```bash
cd "/Users/xingshuozhang/课程/大四上课程/personal-homepage"
python3 -m http.server 8765
```
