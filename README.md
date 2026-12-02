# 舒庆涛 · 在线简历与作品集

线上地址：**https://sqt.beauty/**（作品集）· **https://sqt.beauty/resume.html**（简历）

## 结构

```
site/
├── index.html              作品集（深色·长明主题，内嵌可玩 demo）
├── resume.html             简历（浅色宣纸，A4 可打印）
├── css/base.css            共用设计系统：色板变量、按钮、卡片、导航、手机框、打印
├── css/portfolio.css       作品集专属版式
├── css/resume.css          简历专属版式
├── play/changming.html     《长明：守灯廿一夜》单文件游戏（143 KB，零外部请求）
├── assets/img/             游戏截图 3 张 + 封面（webp，最大 32 KB）+ 图标
├── assets/video/           竖屏实机录屏 3.2 MB（preload=none，点了才加载）
└── assets/*.pdf|*.docx     简历下载版
```

## 内容来源

全部素材取自 `E:\DSH游戏工作室\1长明\changming`（游戏本体、构建产物、商店物料）。
旧的 VR / 三维 / 平面作品集与原 docx 简历已整体归档到 `_build/legacy/`，不再上线。

## 怎么玩

作品集里的游戏入口不是小 iframe，而是「封面 + 试玩按钮」：点开后在 `.play-layer` 全屏层里以真手机尺寸（100% 视口）跑游戏。

别改回小框内嵌 iframe：720×1280 的界面缩到 320 宽只有 44%，字看不清、按钮点不中。也**别用 `<dialog>` 做这层**——dialog 在 top layer 会把 iframe 内的触摸吞掉（实测点击和拖动都失效），普通 `position:fixed` 的 div 才收得到。

## 改东西

- 换文案：直接改 `index.html` / `resume.html`
- 换素材：覆盖 `assets/img/` 下同名文件即可；游戏本体更新后重跑导出，覆盖 `play/changming.html`
- 部署：`bash deploy.sh "这次改了什么"`（仓库 SHU543/sqt-beauty，master）

## 部署注意

- 系统代理会让 `git push` 返回 403，`deploy.sh` 已内置清空 `http_proxy/https_proxy`
- 仓库历史里有一次提交带了 78 MB 视频，完整 `clone/fetch` 会断线；`deploy.sh` 改用 `--filter=blob:none` 的 partial clone，只取 commit/tree，然后整树替换推送
- `CNAME`（`sqt.beauty`）必须留在仓库根，整树替换时脚本会从旧提交里取回；丢了自定义域名会失效
- Pages 构建要几分钟，推完刷新 https://sqt.beauty/ 看
- `deploy.sh` 会同步 `index.html`、`resume.html`、`css/`、`assets/`、`play/`，其余文件不带
