# JQ源（deb 源）

Sileo / APT 格式的 deb 源，先空源，等完整越狱出来再往里放插件。

源地址（建好仓库开 Pages 后）：https://jqjunqi.github.io/deb-source/

## 结构

- `Release` — 源信息和 Packages 的校验和，Sileo 先读它
- `Packages` / `Packages.gz` — 插件清单（现在是空的）
- `debs/` — .deb 文件放这里
- `index.html` — 浏览器打开源地址看到的页面，带「添加到 Sileo」按钮
- `tools/update.py` — 重新生成 Packages / Packages.gz / Release
- `.nojekyll` — 让 GitHub Pages 原样发布这些文件

## 加插件

1. .deb 丢进 `debs/`
2. `python3 tools/update.py`
3. 上传整个目录（GitHub 仓库根目录）

只留每个插件最新版，旧版 .deb 删掉再跑 update.py。
