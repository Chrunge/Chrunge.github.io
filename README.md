# 云海小鲸

个人博客与作品书架，使用 Jekyll 构建，由 GitHub Actions 检查并部署到 GitHub Pages。

- 网站：<https://chrunge.github.io/>
- 仓库：<https://github.com/Chrunge/Chrunge.github.io>，发布分支 `master`
- 本地源码：使用自己的克隆目录；文档以 `D:\Projects\personal-blog` 为示例
- [使用说明书](docs/使用说明书.md)：写作、图片、手动提交、预览与排错
- [架构说明](docs/architecture.md) · [架构图](docs/architecture.svg)：源码、生成数据与发布流程
- [维护历史](docs/HISTORY.md)：迁移、改版、问题排查与清理记录
- [素材致谢与授权](THIRD_PARTY_NOTICES.md)

导航：首页、博客、[朝代历史线](https://chrunge.github.io/Chinese-Dynasty-Timeline/)、[山河纪年](https://chrunge.github.io/Chinese-Dynasty-Map-Timeline/)、[庄子](https://chrunge.github.io/Zhuzibaijia/)、[论语](https://chrunge.github.io/Zhuzibaijia/lunyu/)、[道德经](https://chrunge.github.io/Zhuzibaijia/daodejing/)、[作品](https://chrunge.github.io/works/)、归档、标签、关于。作品收录小说、专题笔记与漫画。

日常更新只需编辑 Markdown 和图片，提交并推送。Pages 来源使用 **GitHub Actions**；发布前的内容生成、检查和部署由工作流完成。

### 诸子百家阅读页

[《庄子》内篇七篇](https://chrunge.github.io/Zhuzibaijia/)、[《论语》二十篇](https://chrunge.github.io/Zhuzibaijia/lunyu/)和[《道德经》八十一章](https://chrunge.github.io/Zhuzibaijia/daodejing/)的页面、插图和校对数据由 [Zhuzibaijia](https://github.com/Chrunge/Zhuzibaijia) 仓库维护。博客发布时按[工作流](.github/workflows/jekyll-gh-pages.yml)指定的提交读取 `site/` 并放入站点的 `Zhuzibaijia/`。本地只预览博客时，导航链接打开已发布的阅读页。《论语》的[陈蔡问对](https://chrunge.github.io/Zhuzibaijia/lunyu/#chen-cai)可从《卫灵公》15.1 的延伸阅读进入。

更新书稿后，先验收并推送阅读页仓库，再更新博客工作流中“读取诸子百家阅读页”的 `ref`。两者共用博客的 Pages 发布任务。

## 提交邮箱与隐私

在 GitHub「Settings → Emails」启用隐藏邮箱，复制 GitHub 为账户提供的 noreply 地址。在本地仓库目录执行（将占位内容替换为自己的地址）：

```powershell
git config user.email "ID+username@users.noreply.github.com"
git config --get user.email
```

此设置只影响该仓库之后创建的提交。网页端提交也应启用邮箱隐私保护；它不会清除旧提交中的真实邮箱。修改当前文件同样不会删除 Git 历史、他人的克隆或外部缓存。

公开仓库中的 Markdown 源码也是公开内容；`published: false` 只控制网页展示。私人原稿和脱敏前备份应保存在仓库外，不应提交。详细操作见[使用说明书](docs/使用说明书.md)。
