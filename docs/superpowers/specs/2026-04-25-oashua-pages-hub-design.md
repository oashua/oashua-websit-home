---
name: oashua-pages-hub
description: oashua GitHub Pages 链接展示网站 — 终端风格，动态获取，HTML+CSS分离
type: project
---

# oashua Pages 链接展示网站设计

**目标**：在 `oashua.github.io` 主站首页创建一个终端/黑客风格的链接展示页，陈列 oashua 账户所有开放 GitHub Pages 的链接。

**部署位置**：`oashua.github.io` 仓库（替换现有 Jekyll 博客）

## 架构

- **文件结构**：`index.html` + `style.css` 两个文件（方案 B：HTML + 分离 CSS）
- **数据获取**：动态 — 页面加载时通过 GitHub API 拉取 `has_pages === true` 的仓库
- **无构建步骤**：纯静态文件，直接推送即可

## 视觉风格

- 黑色背景，绿色主色调（经典终端风格）
- 模拟终端界面：顶部标题栏 `oashua@github:~/pages $`
- CRT 扫描线效果（纯 CSS，微妙横条纹覆盖）
- 等宽字体（monospace），光标闪烁动画

## 页面结构

1. **终端标题栏**：`oashua@github:~/pages` — 终端窗口头部样式
2. **欢迎行**：`> ls -la ~/pages/` — 模拟 ls 命令输出
3. **链接列表**（动态渲染）：每个 Pages 项目以终端文件列表格式呈现
   - 格式：`drwxr-xr-x  仓库名  描述  →  URL`
   - 描述为空时只显示仓库名和链接
4. **底部**：闪烁光标 + `$ _`

## 交互与动画

- 链接悬停：亮绿色高亮 + 发光效果（CSS text-shadow）
- 光标闪烁：CSS animation
- CRT 扫描线：CSS overlay
- 响应式布局，移动端适配

## JavaScript 逻辑

- 页面加载时 fetch `https://api.github.com/users/oashua/repos?per_page=100`
- 过滤 `has_pages === true`，但**排除** `oashua.github.io` 仓库（展示页本身就部署在此，无需自引用）
- 仓库 URL 格式：`https://oashua.github.io/{repo_name}/`
- 动态渲染为终端风格的链接列表

## 错误处理

- API 请求失败时，显示终端风格的红色错误消息：`ERROR: connection timeout. Please check network.`
- 不做硬编码 fallback，保持纯粹动态获取

## 降级与兼容

- 纯 CSS 动画，无 JavaScript 依赖的动画部分
- JavaScript 仅用于 API 获取和渲染
- 响应式设计适配移动端