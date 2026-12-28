# 复习笔记（多设备查看）

以前这个页面把文件夹信息和 PDF 内容都存在**各自浏览器的本地存储**里（`localStorage` + `IndexedDB`），所以电脑上传的文件只有电脑那个浏览器能看到，手机打开是空的。

现在数据源改成了仓库里的两个共享位置，GitHub Pages 会把它们公开给所有设备：

- `library.json`：文件夹和 PDF 的目录结构（文件名、所属文件夹、大小、日期、PDF 路径）
- `pdfs/`：所有 PDF 文件本体

手机、平板、其他电脑打开同一个网址就是**只读查看模式**，不需要配置任何东西。电脑端点击文件会在新标签页用浏览器自带的 PDF 查看器直接打开；手机/平板等触屏设备则使用页面内嵌的 PDF.js 查看器直接预览，不依赖浏览器自带的 PDF 预览能力，微信等内置浏览器也能看。PDF.js 文件放在 `vendor/pdfjs/` 里随仓库一起发布，不依赖外部 CDN。

## 电脑端上传（网页内直接完成）

1. 用电脑打开网站：<https://ikite071105.github.io/My_NoteBookOnline/>
2. 点击右上角的齿轮（同步设置）
3. 创建一个只属于本仓库的 GitHub Token（Fine-grained PAT）：
   - 打开 <https://github.com/settings/personal-access-tokens/new>
   - Repository access 选择 **Only select repositories** → `My_NoteBookOnline`
   - Permissions → **Contents** 设为 **Read and write**
   - 生成后复制 Token
4. 把 Token 粘贴到设置框，点「测试并保存」

保存成功后，电脑端会出现「新建文件夹」「上传 PDF」按钮，以及重命名/删除按钮。之后的每次上传/改名/删除，都会通过 GitHub API 直接提交到仓库的 `library.json` 和 `pdfs/`。

> Token 只保存在这台电脑浏览器的 `localStorage` 里，不会提交进仓库。建议只授予这一个仓库的 Contents 权限，不要用全权限 Token。

上传完成后，GitHub Pages 需要 1-2 分钟重新部署，手机端刷新页面即可看到。

## 旧版数据迁移

之前已经用旧版网页传到电脑浏览器里的 PDF 不会自动消失。在电脑上打开「同步设置」时，如果检测到旧版本地数据，会出现「迁移旧版 PDF 到云端」按钮，一键把这些 PDF 和文件夹结构上传到仓库（需要先配置好 Token）。迁移不会删除本机旧缓存。

## 其他说明

- PDF 是公开可访问的（仓库为 public），不要放敏感内容。
- 单个文件受 GitHub 限制，建议小于 50MB；仓库和 Pages 站点也有容量限制。
- 不需要手动把 PDF 放进工程文件夹；网页内的上传按钮会自己提交到 `pdfs/`。如果你确实手动放了文件，也要同步更新 `library.json` 才会显示。
