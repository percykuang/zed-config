# zed-config

个人 [Zed](https://zed.dev) 编辑器配置，仓库本身就是 `~/.config/zed` 目录。

## 新电脑上使用

1. 安装 Zed：从 <https://zed.dev/download> 下载，或 `brew install --cask zed`
2. 拉取配置（Zed 首次启动前或退出 Zed 后执行）：

   ```bash
   # 如果 ~/.config/zed 已存在（Zed 启动过），先备份
   [ -d ~/.config/zed ] && mv ~/.config/zed ~/.config/zed.bak-$(date +%Y%m%d)
   git clone ssh://git@ssh.github.com:443/percykuang/zed-config.git ~/.config/zed
   ```

3. 打开 Zed：`settings.json` 里的 `auto_install_extensions` 会自动安装扩展。
4. 安装 `zed` 命令：在 Zed 里按 ⌘⇧P，运行 `cli: install`。
5. 字体需另装：代码用 **Input**，回退 **SauceCodePro Nerd Font**（`brew install --cask font-sauce-code-pro-nerd-font`）。

## 配置要点

| 类别 | 内容 |
| --- | --- |
| 布局 | VS Code 式：文件 / Git / 大纲在左，AI 在右，终端在下；隐藏项目根目录，不合并单子目录 |
| 字体 | 代码 Input 15 号、行高 1.5；界面 macOS 系统字体 18 号 |
| 编辑 | 缩进 2 空格、光标不闪、离开窗口自动保存、行内显示报错、显示缩略图 |
| AI | 用 Claude Agent（ACP）；关闭 Zed 自带补全和登录按钮 |
| 快捷键 | VS Code 方案 |

项目级配置（如用 oxlint / oxfmt 的项目）放在各项目仓库的 `.zed/settings.json` 里，不在这里。

## 日常同步

```bash
cd ~/.config/zed && git add -A && git commit -m "update" && git push   # 推送本机改动
cd ~/.config/zed && git pull                                            # 拉取其他电脑的改动
```
