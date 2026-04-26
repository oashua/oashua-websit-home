# oashua Pages Hub 实现计划

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** 在 oashua.github.io 主站首页创建一个终端风格的链接展示页，动态陈列所有开放 GitHub Pages

**Architecture:** 单页应用，index.html + style.css 分离结构。页面模拟终端界面，通过 GitHub API 动态获取 has_pages 仓库列表并渲染为 ls 命令输出风格的链接列表。纯 CSS 实现所有视觉效果（CRT 扫描线、光标闪烁、悬停发光），JavaScript 仅用于 API 获取和 DOM 渲染。

**Tech Stack:** HTML5, CSS3, Vanilla JavaScript, GitHub REST API

---

## File Structure

- Create: `index.html` — 主页面，包含终端骨架 HTML 和 JavaScript 逻辑
- Create: `style.css` — 所有样式，终端视觉风格、CRT 效果、动画、响应式布局

---

### Task 1: style.css — 终端视觉风格与动画

**Files:**
- Create: `style.css`

- [ ] **Step 1: 创建 style.css，包含完整的终端风格样式**

```css
/* Base reset & terminal background */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  background: #0a0a0a;
  color: #00ff41;
  font-family: 'Courier New', Courier, monospace;
  min-height: 100vh;
  padding: 0;
  overflow-x: hidden;
}

/* Terminal window container */
.terminal {
  max-width: 800px;
  margin: 40px auto;
  border: 1px solid #00ff41;
  border-radius: 4px;
  background: #0d0d0d;
  position: relative;
}

/* Terminal title bar */
.terminal-bar {
  background: #1a1a1a;
  border-bottom: 1px solid #00ff41;
  padding: 6px 12px;
  font-size: 13px;
  color: #00ff41;
  display: flex;
  align-items: center;
  gap: 8px;
}

.terminal-bar::before {
  content: '● ● ●';
  color: #ff5f56;
  letter-spacing: 4px;
  font-size: 10px;
}

/* Terminal body */
.terminal-body {
  padding: 16px 20px;
  line-height: 1.6;
  font-size: 14px;
  min-height: 300px;
}

/* Command prompt lines */
.prompt {
  color: #00ff41;
  margin-bottom: 2px;
}

.prompt-symbol {
  color: #00ff41;
}

/* ls output header */
.ls-header {
  color: #666;
  margin-bottom: 8px;
}

/* Link entries */
.link-entry {
  display: flex;
  gap: 12px;
  padding: 4px 0;
  align-items: baseline;
  flex-wrap: wrap;
}

.link-entry .perm {
  color: #666;
  font-size: 13px;
  white-space: nowrap;
}

.link-entry .name {
  color: #00cc33;
  white-space: nowrap;
}

.link-entry a {
  color: #00ff41;
  text-decoration: none;
  word-break: break-all;
}

.link-entry a:hover {
  color: #33ff66;
  text-shadow: 0 0 8px #00ff41, 0 0 16px #00ff41;
}

.link-entry .desc {
  color: #888;
  font-size: 13px;
}

/* Arrow symbol */
.arrow {
  color: #00ff41;
}

/* Cursor blink */
.cursor {
  display: inline-block;
  color: #00ff41;
  animation: blink 1s step-end infinite;
}

@keyframes blink {
  0%, 100% { opacity: 1; }
  50% { opacity: 0; }
}

/* Error message */
.error-msg {
  color: #ff3333;
  padding: 8px 0;
}

/* CRT scanline overlay */
.crt-overlay {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  pointer-events: none;
  z-index: 999;
  background: repeating-linear-gradient(
    0deg,
    rgba(0, 0, 0, 0.15) 0px,
    rgba(0, 0, 0, 0.15) 1px,
    transparent 1px,
    transparent 3px
  );
}

/* Responsive */
@media (max-width: 600px) {
  .terminal {
    margin: 20px 12px;
    border-radius: 0;
  }
  .terminal-body {
    padding: 12px 14px;
    font-size: 12px;
  }
  .link-entry {
    gap: 6px;
  }
  .link-entry .perm {
    display: none;
  }
}
```

- [ ] **Step 2: 验证 CSS 文件创建成功**

Run: `ls -la style.css`
Expected: file exists, size > 0

---

### Task 2: index.html — 页面骨架与 JavaScript 逻辑

**Files:**
- Create: `index.html`

- [ ] **Step 1: 创建 index.html，包含终端骨架 HTML 和完整的 JavaScript**

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>oashua@github:~/pages</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="crt-overlay"></div>
  <div class="terminal">
    <div class="terminal-bar">oashua@github:~/pages</div>
    <div class="terminal-body">
      <div class="prompt"><span class="prompt-symbol">$</span> ls -la ~/pages/</div>
      <div id="output"></div>
      <div class="prompt"><span class="prompt-symbol">$</span> <span class="cursor">_</span></div>
    </div>
  </div>

  <script>
    const API_URL = 'https://api.github.com/users/oashua/repos?per_page=100';
    const BASE_URL = 'https://oashua.github.io';
    const EXCLUDED_REPO = 'oashua.github.io';
    const output = document.getElementById('output');

    async function loadPages() {
      try {
        const res = await fetch(API_URL);
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        const repos = await res.json();

        const pagesRepos = repos
          .filter(r => r.has_pages && r.name !== EXCLUDED_REPO)
          .sort((a, b) => a.name.localeCompare(b.name));

        if (pagesRepos.length === 0) {
          output.innerHTML = '<div class="ls-header">total 0</div>';
          return;
        }

        output.innerHTML = `<div class="ls-header">total ${pagesRepos.length}</div>` +
          pagesRepos.map(r => {
            const url = `${BASE_URL}/${r.name}/`;
            const desc = r.description ? `<span class="desc">// ${r.description}</span>` : '';
            return `<div class="link-entry">` +
              `<span class="perm">drwxr-xr-x</span>` +
              `<span class="name">${r.name}</span>` +
              `${desc}` +
              `<span class="arrow">→</span>` +
              `<a href="${url}" target="_blank">${url}</a>` +
              `</div>`;
          }).join('');

      } catch (err) {
        output.innerHTML = `<div class="error-msg">ERROR: connection failed. Please check network and try again.</div>`;
      }
    }

    loadPages();
  </script>
</body>
</html>
```

- [ ] **Step 2: 验证 HTML 文件创建成功**

Run: `ls -la index.html`
Expected: file exists, size > 0

---

### Task 3: 本地浏览器验证

**Files:**
- Verify: `index.html`
- Verify: `style.css`

- [ ] **Step 1: 在浏览器中打开 index.html 进行视觉验证**

Run: `python3 -m http.server 8080 &`
然后在浏览器访问 `http://localhost:8080`

验证点：
1. 黑色背景、绿色文字的终端风格
2. CRT 扫描线效果可见
3. 顶部标题栏显示 `oashua@github:~/pages`
4. `ls -la ~/pages/` 命令行可见
5. GitHub Pages 链接列表正确渲染（7个仓库，不含 oashua.github.io）
6. 链接悬停时有亮绿色发光效果
7. 底部光标闪烁动画正常
8. 描述为空的仓库不显示 desc 行
9. 有���述的仓库显示 `// 描述内容`
10. 移动端窄屏下 perm 列隐藏，布局正常

- [ ] **Step 2: 关闭本地服务器**

Run: `kill %1`

---

### Task 4: 提交

**Files:**
- `index.html`
- `style.css`

- [ ] **Step 1: 初始化 git 仓库并提交**

```bash
cd /home/hushaohua/code/github-pages
git init
git add index.html style.css
git commit -m "$(cat <<'EOF'
feat: add oashua Pages hub terminal-style showcase page

Dynamic GitHub Pages link listing via API, terminal/hacker visual theme,
CRT scanline effect, blinking cursor, responsive layout.

Generated with [Claude Code](https://claude.ai/code)
via [Happy](https://happy.engineering)

Co-Authored-By: Claude <noreply@anthropic.com>
Co-Authored-By: Happy <yesreply@happy.engineering>
EOF
)"
```

Expected: commit successful