# echomind_web

EchoMind 前端 �?SPA 单页应用，GitHub Pages 部署�?
## 文件

| 文件 | 说明 |
|------|------|
| `index.html` | SPA 页面结构 |
| `styles.css` | 低对比蓝色疗愈风�?|
| `app.js` | 前端全部逻辑（登录、MBTI、测试、聊天、个人页�?|
| `echomind-shared.js` | echomind-shared 的浏览器构建（UMD，全局变量 `EchoMindShared`�?|

## 部署

1. 推送至 GitHub Pages 分支
2. �?`app.js` 行首通过 `window.ECHOMIND_API_BASE_URL` 配置后端 API 地址

## 无密�?
前端代码不含任何密钥。Supabase anonKey 从后�?`/api/config` 动态获取�?
