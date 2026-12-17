# Transclase Free 官网

静态站点，纯 HTML/CSS，无构建步骤、无外部依赖。

## 页面

- `index.html` — 主页
- `support.html` — 支持 / 常见问题
- `privacy.html` — 隐私政策
- `style.css` — 黑白主题，自动适配浅色/深色
- `img/` — 图标与应用截图

## 本地预览

```
cd transclase-free-site
python3 -m http.server 8080
```

打开 http://localhost:8080 。加 `?lang=en` 可预览英文；语言切换会记在 localStorage。

## 待办

- 上架后把 `index.html` 里 `data-store-link` 的 `href="#"` 换成真实的 App Store 链接
- 部署到 GitHub Pages 后添加 `CNAME`
