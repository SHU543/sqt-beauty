# 舒庆涛 · 在线简历与作品集

线上地址：**https://sqt.beauty/**（作品集）· **https://sqt.beauty/resume.html**（简历）

## 定位

大专 2027 届在读（虚拟现实技术应用），找**实习**。两个方向并列，不再只押 AI 小游戏：

- **AI 小游戏**：《长明：守灯廿一夜》，单文件 H5，点开就能玩
- **虚拟现实技术应用**：UE5 纯蓝图疏散演练（团队，本人做交互程序）、Unity 2D 课程项目、Max/Blender 三维基础

写文案的硬规矩：**不夸大**。团队项目写清是谁做的，没做完的功能明说不显示，VR 头显版本没做就不提。页面上有专门的「不是我做 / 没做完」区块——这一块是可信度来源，别删。

## 结构

```
site/
├── index.html              作品集：两个入口 + 游戏试玩 + VR 段 + 流程
├── resume.html             简历：STAR 结构，A4 可打印
├── css/base.css            共用设计系统：色板变量、按钮、卡片、导航、手机框、打印
├── css/portfolio.css       作品集版式（entry- / vr- / unity- 前缀为本次新增）
├── css/resume.css          简历版式（intent- / star / proj-note 为本次新增）
├── play/changming.html     《长明》单文件游戏（约 200 KB，零外部请求）
├── assets/img/             游戏截图 4 + VR 实机/编辑器 6 + Unity 关卡美术 3 + 建模 1
├── assets/video/           竖屏实机录屏 3.2 MB（preload=none）
└── assets/                 舒庆涛-虚拟现实与游戏开发-简历.docx / .pdf
```

## 素材怎么来的（别手改，重跑脚本）

| 产物 | 来源 | 生成脚本 |
|---|---|---|
| `assets/img/vr-*.webp` | `I:\小组毕业设计\_scratch\` 的 PIE 截图与编辑器视口截图、`04_贴图与UI\...\_预览_切图总览.png` | `_build/make_vr_images.py` |
| `assets/img/unity-stage-*.webp` | `I:\Unity\大二下作业\期末\qimo\Assets\art\changjin\` 各关卡背景 | 同上 |
| `assets/img/blender-char.webp` | `I:\blender\大二下\第五周\...\三视图2.jpg` | 同上 |
| `assets/img/changming-*` | `E:\DSH游戏工作室\1长明` 导出的商店物料 | 手动覆盖 |
| `play/changming.html` | 游戏工程构建产物 | `node _build/sync-game.mjs` |
| `assets/*.docx|*.pdf` | `_build/make_resume_docx.py` 生成 docx，再用 Word COM 导 PDF | 见下 |

生成简历 PDF：

```bash
python _build/make_resume_docx.py          # 出 docx（2 页 A4）
```

再用 Word 打开另存为 PDF，或 PowerShell 调 Word COM 的 `SaveAs2($dst, 17)`。

> PIE 截图裁掉了 UE 顶部菜单栏（`make_vr_images.py` 里的 crop 参数），底部编辑器状态栏保留——它在视觉上能证明「这是真的在引擎里跑的画面」。编辑器视口的图（`vr-scene.webp`、`vr-assembly.webp`）图注必须写明「不是实机截图」。

## 怎么玩

作品集里的游戏入口不是小 iframe，而是「封面 + 试玩按钮」：点开后在 `.play-layer` 全屏层里以真手机尺寸（100% 视口）跑游戏。

别改回小框内嵌 iframe：720×1280 的界面缩到 320 宽只有 44%，字看不清、按钮点不中。也**别用 `<dialog>` 做这层**——dialog 在 top layer 会把 iframe 内的触摸吞掉（实测点击和拖动都失效），普通 `position:fixed` 的 div 才收得到。

## 游戏本体怎么更新

`play/changming.html` 是从 `E:\DSH游戏工作室\1长明\changming` 构建出来的单文件，不要手改。

改完 `game.js` 后，双击项目根目录的 **`同步游戏到网页.cmd`**（或跑 `node _build/sync-game.mjs`），它会构建、覆盖 `site/play/changming.html`、改写首页与简历里的体积/行数、再跑 `deploy.sh` 推站。

**2026-12-02 踩过的坑**：站点一度用的是 11-27 的旧构建，那版教学关里 `sel` 还是 -1，`drawNightHUD` 读 `domains[sel].name` 每帧抛 TypeError，导致 HUD、摇杆、技能钮全都不画。同步必须重新构建，不能只拷旧 `dist`。

## 改东西

- 换文案：直接改 `index.html` / `resume.html`
- 换素材：覆盖 `assets/img/` 下同名文件（`widht/height` 属性要跟着改，否则布局会跳）
- 部署：`bash deploy.sh "这次改了什么"`（仓库 SHU543/sqt-beauty，master）

## 部署注意

- 系统代理会让 `git push` 返回 403，`deploy.sh` 已内置清空 `http_proxy/https_proxy`
- 仓库历史里有一次提交带了 78 MB 视频，完整 `clone/fetch` 会断线；`deploy.sh` 用 `--filter=blob:none` 的 partial clone
- `CNAME`（sqt.beauty）必须留在仓库根，整树替换时脚本会从旧提交里取回；丢了自定义域名会失效
- `deploy.sh` 会同步 `index.html`、`resume.html`、`css/`、`assets/`、`play/`，其余文件不带
