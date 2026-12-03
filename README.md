# LonelyGame 官网

LonelyGame 的静态单页官网，纯 HTML + CSS，无框架、无构建步骤、无外部依赖。

## 文件说明

| 文件 | 说明 |
| --- | --- |
| `index.html` | 页面结构与文案 |
| `styles.css` | 全部样式（深色主题、响应式、动效） |
| `hold_on/` | 《坚守阵线》专属目录：`privacy.html`（隐私政策页）、`styles.css`（页面样式副本）与游戏截图 `hold-on-main.png`（封面/主菜单）、`hold-on-battle.png`（战斗）、`hold-on-start.png`（抽兵） |
| `fracture/` | 《霓虹战争：破碎》专属目录：`privacy.html`（隐私政策页）、`styles.css`（页面样式副本）与 publish 截图 `fracture-home.png`（主菜单）、`fracture-battle.png`（战斗）、`fracture-fail.png`（失败结算） |
| `lg-logo.png` | 站点 logo（同时用作 favicon） |

## 本地预览

直接双击 `index.html` 用浏览器打开即可。也可以起一个本地服务：

```powershell
python -m http.server 8000
# 然后访问 http://localhost:8000
```

## 上线前需要改的地方

1. **新增作品**：搜索 `<!-- 产品列表`，复制一个 `<li class="game-card">` 结构（封面图 + 标题 + 简介 + 标签 + 详情锚点）；再复制一份 `#hold-on` 详情区块，改 id、文案与截图。
2. **游戏截图**：替换 `hold_on/` 下的图片时，同步修改 `<img>` 的 `alt`、`width/height` 与 `figcaption`。
3. **年份**：页脚的 `© 2026` 按需更新。
4. **隐私政策**：`hold_on/privacy.html` 由 `privacy-policy-template.docx` 生成，其中 `【注册地址详细信息】`、`【电话号码】`、`【数据类型】`、SDK 名称与隐私政策链接等 `【】` 占位符，需按实际运营主体与接入的 SDK 补齐；页面顶部与正文中的更新/生效日期需保持一致。页面样式使用同目录下的 `styles.css`，logo 使用根目录 `lg-logo.png`。
5. **新增游戏的隐私政策**：每个游戏一个目录（如 `hold_on/`、`fracture/`）。复制一份现有游戏目录为新目录，改页面文案后，在对应 `<li class="game-card">` 的 `.game-actions` 中加入 `.game-privacy` 链接。

联系邮箱已配置为 `lonelygame@zohomail.com`（`href="mailto:..."` 与显示文字两处，如需更换请同时改这两处）。

## 设计说明

- 品牌标语：**在孤独里，遇见另一个自己。** 用作首屏主标题与页脚落款。
- 深色主题（主色 `#0a0c10`，强调色 `#6cc6ff`），文字与背景对比度满足可读性要求。
- logo 原图为白底方图，因此在页头、首屏、页脚均放在白色圆角徽章 / 底板中展示，避免与深色背景硬切割。
- 断点：`900px`（首屏与关于区转单列）、`620px`（移动端微调），已在 1440 / 768 / 390 三个宽度下验证无横向溢出。
- 已适配 `prefers-reduced-motion`，系统开启「减少动态效果」时关闭浮动与旋转动画。