# DeepSeek 本地查看器

纯前端 PWA，用于导入 DeepSeek 导出的 ZIP，本地浏览、搜索、收藏、导出。

## 功能

- 导入 `deepseek_data-日期.zip`（支持新版 chat_sessions 和旧版 conversations.json）
- 保留消息树与分支切换
- 全文搜索 + 直达具体消息
- 收藏搜索结果，方便下次跳转
- 导出：Markdown / PDF（打印） / ZIP / **苹果备忘录兼容 HTML**
- 浅色暖灰主题，适合长时间阅读
- 手机屏幕适配

## 安装 / 使用

1. 从本仓库下载 ZIP 或克隆。
2. 用浏览器（推荐 Chrome）打开 `index.html`。
3. 手机：Chrome 菜单 →「添加到主屏幕」。
4. 点「导入」选择 DeepSeek 导出的 ZIP。

## 苹果备忘录导出

工具栏「备忘录」按钮会下载一个干净的 HTML 文件。
在 iPhone 上打开该 HTML，选中内容复制，或用「分享」到备忘录即可。

数据全部存在浏览器本地（IndexedDB + localStorage），不会上传。
