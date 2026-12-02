# fcitx5-win11-theme

仿 Windows 11 输入法候选框（IME candidate bar）的 [fcitx5](https://github.com/fcitx/fcitx5) `classicui` 主题，包含浅色、深色、两者的去阴影变体（`-flat`）以及黑白无阴影版，共五套。

![浅色](screenshots/light.png)

![浅色·去阴影](screenshots/light-flat.png)

![深色](screenshots/dark.png)

![深色·去阴影](screenshots/dark-flat.png)

![黑白无阴影](screenshots/mono.png)

## 特点

- 白 / 深灰面板，圆角 + **真实投影**（见下方说明）；`win11-flat` / `win11-dark-flat` 为各自的无投影变体（面板铺满窗口 + 1px 描边），`win11-mono` 为无投影的黑白变体
- 选中候选是内缩的浅灰胶囊：`#f0f0f0`（浅色）/ `#383838`（深色）
- 强调竖条**紧贴胶囊左缘**，圆角胶囊状：`#005fbd`（浅色）/ `#4cc2ff`（深色）/ `#111111`（黑白）
- 序号与候选文字同色（近黑 / 纯白），注释（rime 的拼音提示）灰色
- 尺寸按 Windows 11 官方截图逐块量过，以字高为单位：
  - 面板高 ≈ 2.3 字高，胶囊高 ≈ 1.7 字高
  - 胶囊左内边距（含蓝条）≈ 0.9 字高，右内边距 ≈ 0.5 字高
  - 面板外留白 ≈ 0.2–0.3 字高，胶囊之间 ≈ 0.2 字高
  - 蓝条 ≈ 0.27 × 1.07 字高

> **为什么阴影是画在图片里的？**
> fcitx5 的 Wayland 输入法弹窗（`zwp_input_popup_surface_v2`）不会得到合成器的窗口阴影，`[InputPanel/ShadowMargin]` 在 classicui 的 Wayland 路径上也不参与尺寸计算。所以 `panel.svg` 里用 10px 透明边距 + `feGaussianBlur` 把投影烘焙进面板图，配合 `Background/Margin` 把窗口撑大一圈，投影就是真正的 alpha 通道叠在桌面上。

## 环境

- fcitx5 5.1.x（需要 `classicui`，即 `fcitx5` 主包）
- Wayland（Hyprland / KWin 等）或 X11
- 主题按 96 DPI、候选字体 12pt 调校；其他字号下比例基本保持，但 `Highlight/Margin` 可能需要微调

已知限制：GNOME 下候选框由 GNOME Shell 的 [kimpanel 扩展](https://github.com/wengxt/gnome-shell-extension-kimpanel) 绘制，classicui 主题**不生效**。

## 安装

```bash
mkdir -p ~/.local/share/fcitx5/themes
cp -r themes/win11 themes/win11-dark themes/win11-flat themes/win11-dark-flat themes/win11-mono ~/.local/share/fcitx5/themes/
```

编辑 `~/.config/fcitx5/conf/classicui.conf`：

```ini
# 横向候选
Vertical Candidate List=False
# 字体（主题按 12pt 比例调校）
Font="Sans 12"
# 浅色版
Theme=win11
# 深色版（跟随系统深浅色时使用 DarkTheme）
DarkTheme=win11-dark
# 可选：去阴影版 Theme=win11-flat / DarkTheme=win11-dark-flat
# 可选：黑白无阴影版 Theme=win11-mono / DarkTheme=win11-mono
UseDarkTheme=True
```

让 fcitx5 重新加载主题——**必须重启进程**：

```bash
fcitx5 -r -d
```

> 注意：`fcitx5-remote -r` 只会重载配置，不会重新加载 classicui 皮肤（实测），改完主题文件后请用上面的命令重启。

## 目录结构

```
.
├── README.md
├── screenshots/
│   ├── light.png
│   ├── light-flat.png
│   ├── dark.png
│   ├── dark-flat.png
│   └── mono.png
└── themes/
    ├── win11/          # 浅色
    │   ├── theme.conf
    │   ├── panel.svg       # 面板 + 烘焙投影
    │   ├── highlight.svg   # 胶囊 + 左侧蓝条
    │   ├── prev.svg
    │   └── next.svg
    ├── win11-dark/     # 深色
    │   └── ...（同上）
    ├── win11-flat/     # 浅色，无阴影（面板铺满窗口）
    ├── win11-dark-flat/# 深色，无阴影
    └── win11-mono/     # 黑白无阴影
```

## 调参

几何是联动控制的，改一个要成对补另一个：

- 胶囊距面板边（左右）= `(ContentMargin - S) + TextMargin - Highlight/Margin.Left`
  - `S` 是 `panel.svg` 里面板距图片边缘的透明投影区：`win11`/`win11-dark` 为 10（`Background/Margin=20`）；`-flat`/`mono` 为 0（`Background/Margin=10`，对应 `ContentMargin` 4/4/0/0）
- 相邻候选的可见空隙 = `2 × TextMargin - Highlight/Margin.Left - Highlight/Margin.Right`
- 胶囊内边距（左右）= `Highlight/Margin.Left / Right`
- 面板上下内边距 = `(ContentMargin.Top - S) + TextMargin.Top - Highlight/Margin.Top`

常用改动：

| 想要的效果 | 改哪里 |
|---|---|
| 候选更松 / 更紧 | `TextMargin.Left/Right`（每次 ±2，候选间距 ±4px） |
| 胶囊里文字更松 | `Highlight/Margin.Left/Right`（同时补 `ContentMargin`/`TextMargin` 保持外留白） |
| 投影更重 / 更散 | `panel.svg` 中阴影 `opacity` / `feGaussianBlur stdDeviation` |
| 换强调色 | `theme.conf` 的 `HighlightBackgroundColor` **和** `highlight.svg` 里蓝条的 `fill` 两处一起改 |
| 背景更深 / 更浅 | `panel.svg` 面板 `fill`、`theme.conf` 的 `Color`（`[InputPanel/Background]`、`[Menu/Background]`） |

## 已知限制

- fcitx5 classicui 不支持官方那种「固定 / 下拉」按钮，也没有候选之间的分隔线；`[InputPanel/PrevPage]/[NextPage]` 只支持图标 + 点击区域（`ClickMargin`），并且仅在候选分页时出现
- 「序号 → 候选字」的间距由输入法提供的 label 字形宽度决定（rime 给的是 `1`），主题无法调整
- 圆角、字体渲染依赖 `librsvg` 与 Pango

## 许可证

[MIT](LICENSE) © 2026 ZAMBAR
