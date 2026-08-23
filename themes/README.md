# Zellij Vitesse Theme 🎨

专为追求**极致专注、清晰高可读性、无视觉干扰**的开发者精心调配的 [Zellij](https://zellij.dev) 终端复用器主题。

灵感源自 [theme-vitesse-dark-custom](https://github.com/fxzer/theme-vitesse-dark-custom) 与 Antfu 的经典 VS Code **Vitesse** 主题体系，针对终端多窗格分屏、状态栏、快捷键胶囊及明暗模式进行了深度定制与对比度重构。

---

## 📸 效果预览

### 🌙 暗色模式 (`vitesse-dark-custom`)
![Dark Mode](assets/dark.png)

### ☀️ 亮色模式 (`vitesse-light-custom`)
![Light Mode](assets/light.png)

---

## ✨ 核心设计哲学

- **🌲 严格的色彩语义化分工**：
  - **翡翠绿 (`#42d392` / `#1c965c`)**：仅用于当前**聚焦选中的窗格边框**、激活标签及正常就绪状态。
  - **暖金橘黄 (`#f5a623`)**：用于**鼠标悬停高亮 (Hover)** 及模式按键指示，温润明媚，彻底去除红调。
  - **质感中灰 (`#8a877d` / `#9ca6b2`)**：用于未激活窗格边框与次级胶囊底色，低调退入背景，不抢视线。
  - **珊瑚红 (`#cb7676` / `#cb5c5c`)**：**严格限定于错误报错与 Git 删减代码**，日常 UI 界面 100% 杜绝多余红色干扰。
- **🌓 完美的深浅双模自适应**：
  - **暗色模式 (`vitesse-dark-custom`)**：采用 `#121212` 极暗沉浸底色，搭配中深石墨灰横条（`#1f242c`）与微提亮深蓝灰按键胶囊（`#2d3440`），层次分明，字迹清晰。
  - **亮色模式 (`vitesse-light-custom`)**：采用 `#ffffff` 纯白工作区，搭配质感淡灰横条（`#e0e4e9`）与稍深一档的冷灰按键胶囊（`#c4ccd6`），呈现如实体按键般的细腻立体微落差。

---

## 🚀 安装与使用

### 1. 下载主题文件

将主题文件 `vitesse.kdl` 放置到 Zellij 的主题目录 `~/.config/zellij/themes/`：

```bash
# 确保主题目录存在
mkdir -p ~/.config/zellij/themes

# 下载 vitesse.kdl 放入 themes 目录
curl -fsSL https://raw.githubusercontent.com/fxzer/zellij-vitesse-theme/main/vitesse.kdl -o ~/.config/zellij/themes/vitesse.kdl
```

> 如果你已克隆本仓库，直接复制即可：
> ```bash
> cp vitesse.kdl ~/.config/zellij/themes/vitesse.kdl
> ```

### 2. 启用主题

在你的 `~/.config/zellij/config.kdl` 中加入以下配置，即可实现**跟随系统/终端自动切换亮/暗模式**：

```kdl
// 暗色模式下自动生效
theme_dark "vitesse-dark-custom"

// 亮色模式下自动生效
theme_light "vitesse-light-custom"
```

> **单主题固定使用**：若想固定使用某一模式，可以配置 `theme "vitesse-dark-custom"` 或 `theme "vitesse-light-custom"`。

---

## 📊 调色板参数一览

### 🌙 暗色模式 (`vitesse-dark-custom`)

| UI 元素 | 赋予色彩 | 色值 (Hex) | 设计意图与视觉体验 |
| :--- | :--- | :--- | :--- |
| **主工作区底色** | 极暗纯黑 | `#121212` | 极高沉浸感，专注代码主战场 |
| **顶底横条底色** | 沉静低调石墨黑 | `#181b20` | 紧密贴合终端 `#121212` 底色，低调沉稳不突兀，杜绝发亮 |
| **未激活按键胶囊** | 质感深蓝灰 | `#2d3440` | 比横条稍亮一档，告别刺眼大白底 |
| **聚焦窗格边框** | 活力翡翠绿 | `#42d392` | 标志性 Vue/Vitesse 绿，高饱和明亮通透，与暖金橘黄完美同频 |
| **未聚焦窗格边框** | 温润暖石灰 | `#8a877d` | 契合米白主题，柔和通透，彻底告别冷蓝与暗沉 |
| **悬停/提示边框** | 明亮暖金黄 | `#f5a623` | 纯正金黄，通透温润 |
| **主文本字体** | 柔和米白 | `#dbd7ca` | 字迹清晰柔和，长时间阅读不累眼 |

---

### ☀️ 亮色模式 (`vitesse-light-custom`)

| UI 元素 | 赋予色彩 | 色值 (Hex) | 设计意图与视觉体验 |
| :--- | :--- | :--- | :--- |
| **主工作区底色** | 纯白 | `#ffffff` | 纯净清爽 |
| **顶底横条底色** | 通透柔雾极淡灰 | `#eef1f4` | 极淡通透柔和，与纯白工作区温润分界，清爽无杂质感 |
| **未激活按键胶囊** | 层次冷灰 | `#c4ccd6` | 比横条稍深一档，形成微落差实体质感 |
| **聚焦窗格边框** | 活力翡翠翠玉绿 | `#1c965c` | 高饱和高能量，通透清晰，与暗色模式翡翠绿完美同频 |
| **未聚焦窗格边框** | 扎实清爽中灰 | `#9ca6b2` | 适度加深，纯白底上轮廓清晰分明，告别发虚 |
| **主文本字体** | 深石墨黑 | `#1f2328` | 极致清晰锐利，无模糊发虚感 |

---

## 💡 推荐搭配

为了获得全终端 100% 视觉大一统体验，建议与以下工具搭配使用：

1. **终端模拟器**：[Ghostty](https://ghostty.org)
2. **Git TUI**：[LazyGit](https://github.com/jesseduffield/lazygit)（边框建议 `activeBorderColor: [cyan, bold]`，选中行 `selectedLineBgColor: [reverse]`）
3. **Diff 查看器**：[git-delta](https://github.com/dandavison/delta)（开启 `detect-dark-light = auto`）

---

## 📄 开源协议

[MIT License](LICENSE)
