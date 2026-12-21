# 舒庆涛 · 在线简历与作品集

线上地址：**https://sqt.beauty/**（作品集）· **https://sqt.beauty/resume.html**（简历）

## 定位

大专 2027 届在读（虚拟现实技术应用），找**实习**。三个方向并列：

- **视频剪辑**（主投方向，2026-12 起）：Premiere Pro / 剪映 / Audition / Photoshop；剪辑作品页 `edit.html` 收四支成片（《建军大业》宣传片、《夏洛特烦恼》翻拍、《SHORTCUTS》快捷键动效、《沉默难鸣》），每部有单独详情页 `edit-*.html`
- **AI 小游戏**：《长明：守灯廿一夜》，单文件 H5，点开就能玩
- **虚拟现实技术应用**：UE5 纯蓝图疏散演练（团队，本人做交互程序）、Unity 2D 课程项目、Max/Blender 三维基础

写文案的硬规矩：**不夸大**。团队项目写清是谁做的，没做完的功能明说不显示，VR 头显版本没做就不提。页面上有专门的「不是我做 / 没做完」区块——这一块是可信度来源，别删。

## 结构

```
site/
├── index.html              作品集：三个入口 + 游戏试玩 + VR 段 + 流程
├── edit.html               剪辑作品列表：四支成片卡片，点详情页
├── edit-jianjun.html       《建军大业》影视宣传片详情
├── edit-xialuo.html        《夏洛特烦恼》经典片段翻拍详情
├── edit-shortcuts.html     SHORTCUTS 快捷键动效详情
├── edit-chenmo.html        《沉默难鸣》校园心理科普短片详情
├── resume.html             剪辑版简历（右上角带证件照）：A4 可打印
├── css/base.css            共用设计系统：色板变量、按钮、卡片、导航、手机框、打印
├── css/portfolio.css       作品集版式（entry- / vr- / unity- 前缀）
├── css/resume.css          简历版式（intent- / star / proj-note / proj-shot / resume-photo）
├── css/edit.css            剪辑作品列表与详情页版式
├── play/changming.html     《长明》单文件游戏（约 200 KB，零外部请求）
├── assets/img/             游戏截图 4 + VR 实机/编辑器 6 + Unity 关卡美术 3 + 建模 1 + 剪辑截图 edit-* + 证件照 resume-photo.webp
├── assets/video/           竖屏实机录屏 3.2 MB + 四支剪辑成片网页版 edit-*.mp4
└── assets/                 舒庆涛-视频剪辑-简历.docx / .pdf（剪辑岗）
```

> 剪辑岗文件名：`edit*.html`、`edit-*.webp`、`edit-*.mp4`；部署脚本 `deploy.sh` 已同步 `edit-*.html`。

## 素材怎么来的（别手改，重跑脚本）

| 产物 | 来源 | 生成脚本 |
|---|---|---|
| `assets/img/vr-*.webp` | `I:\小组毕业设计\_scratch\` 的 PIE 截图与编辑器视口截图、`04_贴图与UI\...\_预览_切图总览.png` | `_build/make_vr_images.py` |
| `assets/img/unity-stage-*.webp` | `I:\Unity\大二下作业\期末\qimo\Assets\art\changjin\` 各关卡背景 | 同上 |
| `assets/img/blender-char.webp` | `I:\blender\大二下\第五周\...\三视图2.jpg` | 同上 |
| `assets/img/changming-*` | `E:\DSH游戏工作室\1长明` 导出的商店物料 | 手动覆盖 |
| `play/changming.html` | 游戏工程构建产物 | `node _build/sync-game.mjs` |
| `assets/*.docx|*.pdf` | `_build/make_resume_docx.py` 生成 docx，再用 Word COM 导 PDF | 见下 |

| `assets/img/edit-*.webp` | 《建军大业》《SHORTCUTS》从原片抽帧；《夏洛特烦恼》《沉默难鸣》用 2026-12-21 指定的单张画面（`_build/edit-shots/`），文件名为 `edit-*-title.webp` | `_build/make_edit_images.py` |
| `assets/video/edit-*.mp4` | 原片 4K/2.5K/720p 转 1280×720 / 30 fps H.264（CRF 27）；SHORTCUTS 原片直拷 | ffmpeg（2026-12-21 转） |
| `assets/resume-shots/*.jpg` | 从四支成片抽的封面帧（800 宽），供 Word 简历嵌入 | `_build/make_edit_images.py` |
| `assets/舒庆涛-视频剪辑-简历.docx` | 剪辑岗 3 页 A4 简历：按 `E:\xwechat_files\...\2026-12\舒庆涛-个人简历.docx` 的版式（右上证件照、灰色图标章节、STAR 项目、页码），第 3 页是 2×2 剪辑作品截图 | `_build/make_resume_template.py`（母版 `_build/ref-resume/ref.docx`，照片 `_build/ref-resume/image9.jpg`） |
| `assets/img/resume-photo.webp` | 同上母版里的证件照 image9.jpg（1280×1706），缩到 640×853 | `_build/make_resume_photo.py` |

生成剪辑岗简历 PDF：

```bash
python _build/make_resume_template.py       # 出 docx（3 页 A4：参考版式 2 页 + 剪辑作品截图页），再用 Word COM 导出同路径 PDF
```

> 2026-12-21 晚：简历从上一版自排的 2 页双栏截图版（`make_resume_edit_docx.py`，保留可查）换成与参考 `舒庆涛-个人简历.docx` 一致的版式，并带回右上角证件照；内容仍为剪辑岗（个人制作《建军大业》/小组翻拍/临摹练习/团队《沉默难鸣》+ 自我评价）。换版时压短了每段文字，四支作品 + 自我评价正好在 A4 第 2 页内，截图放在段前分页的第 3 页（不要用 `add_page_break()`，第二页写满后会多出一张空白页）。简历网页 `resume.html` 抬头也加了同一张证件照 `resume-photo.webp`。

各作品的事实口径（截图与成片可证）：
- 《建军大业》个人制作，片尾署名“宣传片制作人 舒庆涛 20242099”；原片 2560×1440 / 60 fps。
- 《夏洛特烦恼》为视听语言期末**小组作业**（片尾署名 25 级虚拟四班 10 人），网页与简历写“参与剪辑与后期包装”，不写独立完成。
- 《沉默难鸣》为团队作品：**报名表与片尾署名里舒庆涛是导演 / 拍摄，剪辑是王兆晗、刘圆**——页面和简历都如实标注，不能写成他剪辑。
- 《SHORTCUTS》是临摹练习，画面设计出自 GUI ESP（片尾 www.guiesp.com），只作为节奏练习展示，不主张画面原创。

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
- `deploy.sh` 会同步 `index.html`、`resume.html`、`edit-*.html`、`css/`、`assets/`、`play/`，其余文件不带
