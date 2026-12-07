# NEXUS · 技术手记

> 深空暗色 + 霓虹青紫的科技风个人博客。纯静态、零外部依赖、单文件驱动。

线上地址：https://<your-username>.github.io/my-blog/

---

## 特性

- **零依赖**：没有框架、没有构建步骤、没有 CDN 请求，一个 `index.html` 就是全部
- **Canvas 粒子星空** + 网格光效 + 鼠标跟随光晕
- **渐变扫光标题** + 打字机效果
- **IntersectionObserver** 驱动滚动入场，合成器友好的 `transform/opacity` 动画
- **文章阅读器**：点击卡片在当前页展开阅读，支持 `#post-1` 这种可分享链接
- **标签筛选**、响应式布局、`prefers-reduced-motion` 无障碍降级

## 目录结构

```
my-blog/
├── index.html    # 站点全部内容（结构 / 样式 / 逻辑 / 文章数据）
├── .nojekyll     # 关闭 Jekyll 处理，确保静态资源原样发布
└── README.md
```

## 本地预览

直接双击 `index.html` 即可，或起一个静态服务：

```bash
python -m http.server 8080
# 访问 http://localhost:8080
```

## 自定义

打开 `index.html`，脚本顶部有两个地方需要改：

### 1. 基本信息

```js
const CONFIG = {
  github: "https://github.com/your-name",  // GitHub 主页
  author: "NEXUS"                          // 文章署名
};
```

页面上的站点名在 HTML 里搜索 `NEXUS` 替换即可（导航 logo、Hero 标题、页脚各一处）。

### 2. 新增文章

在 `POSTS` 数组里加一个对象，页面会自动渲染卡片、生成序号、同步"已发布文章"计数：

```js
{
  id: 5,                          // 唯一数字
  tag: "系统设计",                 // 同时会成为筛选标签
  date: "2026 / 12 / 07",
  read: "6 min",
  title: "文章标题",
  excerpt: "列表页展示的摘要。",
  body: `
    <h2>小节标题</h2>
    <p>正文段落，支持 <code>行内代码</code>、<strong>加粗</strong>。</p>
    <pre><code>// 代码块</code></pre>
    <blockquote>引用块</blockquote>
    <ul><li>列表项</li></ul>
    <table>...</table>
  `
}
```

> 注意 `body` 用反引号模板字符串，内部不要出现反引号，否则会截断。

## 部署

托管在 GitHub Pages，`main` 分支根目录直接发布：

```bash
git add -A
git commit -m "update blog"
git push
```

推送后约 30 秒自动重新构建，无需任何 CI 配置。

## License

MIT
