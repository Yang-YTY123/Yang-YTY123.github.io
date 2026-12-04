# 阿杨不淌口水 · 个人主页

一个手写的静态小窝：深色为底，可切浅色；没有框架、没有构建步骤、没有统计脚本。

- 线上地址：<https://yang-yty123.github.io/>
- 项目主页：[ASR Transcriber](https://yang-yty123.github.io/asr-transcriber/)

## 本地预览

直接双击 `index.html` 即可。若要让「每日一言」等网络请求以正常的网页源运行，可以在目录里起一个静态服务器：

```powershell
python -m http.server 8000
```

然后打开 <http://localhost:8000/>。

## 结构

```text
.
├─ index.html          # 整页：HTML / CSS / JS 全部内联
├─ assets/
│  ├─ asr-window.webp  # 项目卡截图
│  └─ og.png           # 社交分享图
├─ sitemap.xml
├─ robots.txt
└─ .nojekyll           # 让 GitHub Pages 原样发布，不跑 Jekyll
```

## 改哪里

- 首屏文案、项目卡、折腾清单、博客占位、页脚链接：在 `index.html` 里搜索对应中文即可。
- 深浅色：默认跟随系统，右上角按钮切换，选择记在 `localStorage` 的 `ayang-theme`。
- 每日一言：`v1.hitokoto.cn`，失败时保留本地兜底文案并静默处理。
- Google 站点验证：替换 `<head>` 末尾的 `<!-- GOOGLE_SITE_VERIFICATION -->`。
- 页面资源：HTML 约 46 KB，首屏项目截图约 49 KB；分享图只在社交抓取时加载，不计入首屏。

## 彩蛋

Konami code：`↑ ↑ ↓ ↓ ← → ← → B A`。
