# Bing to Google Redirect

[![Greasy Fork](https://img.shields.io/badge/GreasyFork-安装脚本-670000.svg)](https://greasyfork.org/scripts/574593)

一个 Tampermonkey 用户脚本，自动检测 Google 连通性，在可访问时将 Bing 搜索重定向到 Google；无法访问时在 Bing 页添加 Google 搜索按钮。同时修复国内 Edge 默认搜索引擎的 `{bing:cvid}` 动态重定向导致的代理失效与跳转延迟问题。

## 功能

- **自动重定向**：检测到 Google 可用时，自动从 Bing 搜索跳转到 Google 搜索
- **多域名兜底**：依次尝试 `www.google.com` → `www.google.com.hk`
- **Google 搜索按钮**：当 Google 不可达时，在 Bing 页面添加一个醒目的 Google 搜索按钮（固定定位 + 搜索框内联）
- **修复 Edge Bing 重定向链**：针对国内 Edge 默认搜索引擎的 `{bing:cvid}` 动态跳转，截获搜索词后即刻中断 Bing 加载直跳 Google
- **轻量无依赖**：仅使用 `GM_xmlhttpRequest` 进行连通性检测

## 安装

1. 确保浏览器已安装 [Tampermonkey](https://www.tampermonkey.net/) 扩展
2. 从 Greasy Fork 安装：[点击安装](https://greasyfork.org/scripts/574593)
3. 脚本会在 Bing 搜索时自动运行

## 工作原理

```
用户在浏览器地址栏搜索
       ↓
Bing 接收请求（含 cvid、msb 等动态参数）
       ↓
脚本在 document-start 阶段执行
       ↓
检测 Google 连通性
  ├── 可达 → 立即 window.stop() 中断 Bing 加载，跳转 Google
  └── 不可达 → 在 Bing 页面添加 Google 搜索按钮
```

## 文件

- `Bing to Google Redirect.txt` — 用户脚本源码

## License

[MIT](LICENSE)
