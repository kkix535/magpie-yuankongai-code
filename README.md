# 元空AI · magpie 插件（粘贴网址登录版）

把元空AI 的两条产品线接进 magpie。本版本新增「粘贴网址登录」，无需桌面 Chromium，安卓 magpie APK 可用。

## 渠道

| 渠道 | provider | 登录方式 | 模型 |
|---|---|---|---|
| 酷表 ChatExcel | `chatexcel` | 粘贴网址登录、浏览器登录、从本机导入 | `deepseek-v4.1-flash` |
| E2Sci | `e2sci` | 粘贴网址登录、浏览器登录 | `e2sci-default` |

## 粘贴网址登录（推荐）

不需要 Chromium。步骤：

1. 用任意浏览器（系统 Chrome / 手机浏览器都可）打开 <https://www.chatexcel.com> 并登录。
2. 登录成功后，**在地址栏还带着 `?access_token=...` 的那一刻**（页面会自动清掉参数，动作要快），复制整个网址。
   - 如果地址栏已经被清干净：在登录页按 F12 / 用开发工具看 Network，或重新登录一次。
   - 也可以直接复制 localStorage 里的 `access_token` 值（浏览器控制台输入 `localStorage.getItem('access_token')`）。
3. 在 magpie 里添加供应商 → 选元空AI → 登录方式选「**粘贴网址登录（推荐）**」→ 粘贴刚才的网址或 token → 确定。

插件会自动解析出 `access_token`，调用官方接口验证后保存。E2Sci 同理。

## 安装

```
magpie plugin add <本仓库地址或本地路径>
```

## 许可

MIT
