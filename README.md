# Pravis Gym

Pravis Gym 是一个面向 Obsidian 的结构化力量训练记录插件，帮助你在自己的 Vault 中记录训练内容，并逐步沉淀可回顾的训练数据。

本仓库是 Pravis Gym 的发布仓库，仅包含可直接安装的构建产物，不包含插件源代码。

## 安装

Pravis Gym 当前主要通过 [BRAT](https://github.com/TfTHacker/obsidian42-brat) 安装。

1. 在 Obsidian 的社区插件中安装并启用 **BRAT**。
2. 打开 `Settings → Community plugins → BRAT`。
3. 选择 `Add Beta plugin`。
4. 输入本仓库的 GitHub 地址：`<owner>/<repository>`。
5. 安装并启用 **Pravis Gym**。

安装完成后，Pravis Gym 会出现在 Obsidian 的社区插件列表中。

## 发布文件

每个版本至少包含以下文件，并且应放在仓库根目录：

- `main.js`：插件构建后的 JavaScript 文件
- `manifest.json`：Obsidian 插件元信息
- `styles.css`：插件样式文件

请勿重命名这些文件，或将它们放入子目录，否则 BRAT/Obsidian 可能无法识别插件。

## 版本更新

当仓库发布新版本时：

1. 更新 `manifest.json` 中的 `version`。
2. 替换 `main.js`、`manifest.json` 和 `styles.css`。
3. 提交并推送到 GitHub。
4. 在 Obsidian 中通过 BRAT 检查更新。

## 兼容性

- 平台：Obsidian
- 最低 Obsidian 版本：`1.4.0`
- 桌面端与移动端：均支持

## 反馈与问题

如果你发现问题或有功能建议，请在本仓库的 [Issues](../../issues) 页面提交，并尽量附上：

- Obsidian 版本
- Pravis Gym 版本
- 操作系统与设备类型
- 问题复现步骤
- 相关日志或截图

## License

License 待补充。
