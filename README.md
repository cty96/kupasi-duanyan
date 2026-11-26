# 揭榜任务 · 公开预览发布包

本仓库用于发布已完成检查的 Sage 页面生产构建。入口为 docs/index.html，页面与字体均已打包，路由使用 hash，适用于 GitHub Pages 的仓库子路径。

## 首次开启预览

1. 在 GitHub 创建或指定目标仓库，将本目录内的文件放到 main 分支，保留 docs 与 .github/workflows 的目录结构。
2. 打开仓库 Settings → Pages，将 Build and deployment → Source 设为 GitHub Actions。
3. 在 Actions 查看 Publish GitHub Pages；完成后以 deployment 输出的链接为实际访问地址。

之后更新 main 分支的发布文件会自动重新发布。

本发布包包含生产页面，不含 node_modules、浏览器记录、账号凭据或工作区其他项目。完整开发源码仍保留在 Jiebang-Sage-Rebuild.zip。

## 演示功能

题目列表分页、草稿自动保存与未保存离开提醒、案例覆盖确认、三种案例流程、修改重交与历史报告、具体预置案例结果，以及失效题目提示。附件仅保存名称与大小；身份、运行和报告均为演示内容。

官方配置说明：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site
