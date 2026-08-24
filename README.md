# Zellij Configuration ⚡️

个人定制版 [Zellij](https://zellij.dev) 终端复用工作流配置。

---

## 📁 目录结构

```text
~/.config/zellij/
├── config.kdl          # Zellij 主配置文件（快捷键、双模主题绑定、行为设定）
├── layouts/            # 布局目录
│   └── dev.kdl         # 专属 dev 布局（主终端 35% + AI pi 65% + lazygit 标签页）
├── themes/             # 主题目录
│   ├── README.md       # Vitesse 主题设计理念与调色板说明
│   └── vitesse.kdl     # Vitesse Custom 主题（亮暗双模深度定制）
└── README.md           # 本配置说明文档
```

---

## 🎨 主题配置

* **双模自适应**：系统级根据亮/暗模式自动切换 `vitesse-dark-custom` 与 `vitesse-light-custom`。
* **语义化色彩**：
  * **聚焦窗格**：活力翡翠绿 (`#42d392` / `#1c965c`)
  * **悬停/模式提示**：明亮暖金黄 (`#f5a623`)
  * **未聚焦边框**：温润暖石灰 (`#8a877d` / `#9ca6b2`)
  * **错误/删除**：珊瑚红 (`#cb7676` / `#cb5c5c`)，日常 UI 0% 红色干扰。
* 详情见 [themes/README.md](themes/README.md)。

---

## 📐 布局体系 (`layouts/dev.kdl`)

* **Tab 1 (`dev`)**：
  * 左侧 **35%** 宽度：项目主开发终端（自动启动当前目录）。
  * 右侧 **65%** 宽度：AI 辅助开发终端（默认运行 `pi` 智能编程助手）。
* **Tab 2 (`git`)**：
  * 全屏独立运行 [LazyGit](https://github.com/jesseduffield/lazygit) TUI。

---

## ⚡️ Fish 智能启动与快速跳转

配合 Fish shell 函数实现无感秒级工作区接入：

* **`zj`（当前目录接入）**：在任何项目目录直接敲 `zj`，自动按目录名创建/重连专属 session，并以 `dev` 布局初始化；带参数时透传执行原生 Zellij 命令（如 `zj ls`）。
* **`zs`（全局模糊跳转）**：结合 `zoxide` + `fzf`，在终端任何位置直接敲 `zs`，弹出模糊搜索框，敲几个字母过滤出历史项目，回车自动进入目录并连上 Zellij 会话。
* **`Ctrl + o` -> `d`**：平滑 Detach 离开，后台服务与 AI Agent 进程持续运行。
