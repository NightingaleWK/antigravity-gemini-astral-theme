<div align="center">
  <img src="assets/logo.svg" width="84" alt="Gemini 星辉主题 Logo" />
  <h1>Gemini 星辉主题 (`gemini-astral-theme`)</h1>
  <p><strong>Unofficial Fan Theme for Google Antigravity App v2.42.0+</strong></p>
  <p>以 ZipZipPipe 版 Gemini 娘为灵感的克制办公向昼夜双模式主题合集，内置两套配对预设与对话页右下角 Q 版哈吉咪。</p>
</div>

---

## 内置预设与预览

两套预设均采用**同名昼夜配对**（暗色 / 浅色各一份），在 Antigravity 内切换深浅色模式时会自动同步切换配色、首页壁纸与右下角哈吉咪。

### 1. `Gemini 星辉`（克制半身办公版）

低饱和深邃夜空蓝灰（`#0E1118`）与柔雾晨光白（`#F4F6FB`），右上角半身立绘 + 大面积留白，久看代码最轻松。

| 暗夜模式 (`dark`) | 晨雾明亮模式 (`light`) |
| :---: | :---: |
| <img src="assets/home-wallpaper.jpg" alt="Gemini 星辉 - 暗夜模式首页预览" /> | <img src="assets/home-wallpaper-light.jpg" alt="Gemini 星辉 - 明亮模式首页预览" /> |

### 2. `Gemini 星海专注`（清晰星海版）

保持星海手托星环四芒星的大气清晰构图（零模糊），边缘平滑渐隐融入底色，并沿用同样的护眼层级与昼夜配对。

| 暗夜模式 (`dark`) | 晨雾明亮模式 (`light`) |
| :---: | :---: |
| <img src="assets/cosmic-focus-home-dark.jpg" alt="Gemini 星海专注 - 暗夜模式首页预览" /> | <img src="assets/cosmic-focus-home-light.jpg" alt="Gemini 星海专注 - 明亮模式首页预览" /> |

### 对话页右下角 · 昼夜 Q 版哈吉咪

两套预设在对话页均保留干净的阅读背景，仅在**右下角**锚定一只自适应窗口缩放的 Q 版哈吉咪（无固定 `viewBox` 锚点，不随分栏或窗口缩放被裁剪，也不遮挡输入框与正文；内含两颗缓慢呼吸闪烁的粉/金星芒，支持系统 `prefers-reduced-motion` 自动静止）：

- **暗夜模式**：抱着微光四芒星的夜空哈吉咪（`assets/chat-hajimi.svg`）
- **明亮模式**：捧着星星马克杯喝热咖啡的白天哈吉咪（`assets/chat-hajimi-light.svg`）

---

## 设计特性

- **护眼办公层级**：暗夜模式严格遵守 `sidebar < background < card` 明暗退后层级，避免过重紫雾或刺眼纯白。
- **异色瞳微光配色**：在代码高亮与状态色中克制呼应角色特征——薰衣草紫关键字 / 行内代码、玫瑰粉错误 / 删除提示、暖琥珀警告 / 常量，全部通过 WCAG 对比度校验。
- **纯静态零依赖**：仅包含 `plugin.json`、4 份主题 JSON 与 7 份静态图片/SVG 资源（总计约 `1.8 MB`），无脚本、无外部请求，Windows / macOS / Linux 通用。
- **兼容要求**：需要 **Google Antigravity App `v2.42.0+`**（不支持 Web 端）。

---

## 安装方式

### 方式一：Antigravity CLI 一行安装（推荐）

```bash
agy plugin install https://github.com/NightingaleWK/antigravity-gemini-astral-theme
```

### 方式二：Git Clone / 手动安装（纯桌面端）

将仓库克隆（或下载 ZIP 解压）到 Antigravity 的全局插件目录：

- **macOS / Linux**
  ```bash
  git clone https://github.com/NightingaleWK/antigravity-gemini-astral-theme.git ~/.gemini/config/plugins/gemini-astral-theme
  ```
- **Windows (PowerShell)**
  ```powershell
  git clone https://github.com/NightingaleWK/antigravity-gemini-astral-theme.git "$env:USERPROFILE\.gemini\config\plugins\gemini-astral-theme"
  ```

> 后续更新只需在该目录执行 `git pull`，或重新运行 `agy plugin install`。

### 启用与切换预设

1. 打开 Antigravity App，进入 **Plugins > Installed**，找到 **Gemini 星辉主题**（若界面缓存未刷新，重启一次桌面端即可）。
2. 在 **Themes** 下点击 **`Gemini 星辉`** 或 **`Gemini 星海专注`** 卡片的 **Apply**。
3. 之后随时可在 **Settings > Appearance > Preset** 中切换预设或恢复为 `Default`；切换系统 / 应用深浅色模式会自动触发昼夜变身。

---

## 目录结构

```text
antigravity-gemini-astral-theme/
├── plugin.json                         # 插件清单
├── README.md                           # 使用说明与预览
├── LICENSE                             # MITNC-1.1（MIT + No Capture）代码协议 + 非商用二创说明
├── themes/
│   ├── gemini-astral-dark.json         # Gemini 星辉（暗夜）
│   ├── gemini-astral-light.json        # Gemini 星辉（明亮）
│   ├── gemini-cosmic-focus-dark.json   # Gemini 星海专注（暗夜）
│   └── gemini-cosmic-focus-light.json  # Gemini 星海专注（明亮）
└── assets/
    ├── logo.svg                        # 插件图标
    ├── home-wallpaper.jpg              # 星辉首页（暗夜）
    ├── home-wallpaper-light.jpg        # 星辉首页（明亮）
    ├── cosmic-focus-home-dark.jpg      # 星海专注首页（暗夜）
    ├── cosmic-focus-home-light.jpg     # 星海专注首页（明亮）
    ├── chat-hajimi.svg                 # 对话页右下角 Q 版哈吉咪（暗夜抱星）
    └── chat-hajimi-light.svg           # 对话页右下角 Q 版哈吉咪（明亮捧咖啡）
```

---

## 本地开发与校验

修改配色或素材后，可使用官方 CLI 进行严格校验并同步至本机：

```bash
agy plugin validate --strict .
agy plugin install .
```

---

## 致谢与免责声明

- 本项目配置、文档及 SVG 布局包装代码采用 **`MITNC-1.1`**（MIT + No Capture，`LicenseRef-MITNC-1.1`，详见 [LICENSE](./LICENSE)）；请注意 `MITNC-1.1` 属于 Source-Available 协议，且 `assets/` 下的角色二创美术素材仍严格仅限非商业免费交流使用。
- 本项目为**非官方粉丝开源主题（Unofficial Fan Theme）**，与 Google LLC 无任何隶属、赞助或背书关系；“Gemini” 及 “Antigravity” 均为 Google LLC 的相关商标。
- 角色视觉设定致敬 **ZipZipPipe** 创作的 Gemini 娘拟人形象（参考页面：[genderswapai.com/zh-CN/ai-gijinka/gemini](https://genderswapai.com/zh-CN/ai-gijinka/gemini)）。
- 仓库 `assets/` 中的壁纸与 Q 版插画为基于上述公开角色设定的 AI 辅助二创衍生作品，**仅限免费、非商业的个人学习与社区交流使用**；请勿用于任何商业用途。如原作者或权利方希望调整或移除相关素材，欢迎随时提交 Issue 联系处理。
