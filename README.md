# Design System & Visual Review

给编程助手使用的界面设计与审查指南。它让助手先找出项目已有的设计规则，再检查用户能否完成任务。例如，手机结算页上的按钮看起来对齐了，长地址出现后还能点到吗？

[快速安装](#快速安装) · [查看示例报告](design-system-review/references/example.md) · [设计规范模板](design-system-review/assets/DESIGN.template.md) · [授权与来源](NOTICE.md)

## 快速安装

1. 在 GitHub 的 **Code → Download ZIP** 下载并解压，或运行 `git clone https://github.com/shiroidaoqi/design-system-review.git`。
2. 找到直接包含 `SKILL.md` 的内层 `design-system-review` 文件夹。把整个文件夹复制到目标项目下对应的目录。目录不存在时先创建，已有同名版本时先备份。
3. 重新打开项目，在新对话中尝试下方指令。

| 编程助手与官方说明 | 安装后应能找到的文件 |
| --- | --- |
| [Codex](https://developers.openai.com/codex/skills/) | `.agents/skills/design-system-review/SKILL.md` |
| [Google Antigravity](https://antigravity.google/docs/skills/) | `.agents/skills/design-system-review/SKILL.md` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `.claude/skills/design-system-review/SKILL.md` |

找不到指南时，检查是否多套了一层同名文件夹，以及助手是否允许加载项目内的指南。更新时先比较本地修改，再替换整个子目录。卸载时只移除安装的子目录，项目已有的设计文档可以保留。

## 第一次使用

建议先在测试项目中试用。以下指令可直接复制。

**只检查**

> 使用 design-system-review 审查结算页。只在对话中列出问题，按影响排序，说明复现步骤和证据。不修改项目，不提交订单。

**只写方案**

> 使用 design-system-review，为当前应用写一份 DESIGN.md，说明字体、颜色、间距及组件状态。只写这份文件，列出还需确认的选择。

**修改并复查**

> 使用 design-system-review 修复手机结算页的按钮遮挡。保留支付逻辑，用模拟数据对比修改前后相同尺寸的页面，分别报告长地址、短地址和键盘操作的测试结果。

## 它会检查什么

- [核心指令](design-system-review/SKILL.md)限定修改范围，优先沿用已有组件。
- [设计体系选择](design-system-review/references/systems.md)和[样式规则](design-system-review/references/tokens.md)帮助确定颜色、字号和间距的用途。
- [游戏与移动端](design-system-review/references/game-mobile.md)关注触控、屏幕边缘和玩法信息。
- [验收清单](design-system-review/references/acceptance.md)区分代码检查、实际渲染和交互测试。

指南本身不含执行脚本。实际预览需要项目能运行，且助手有相应工具。只有截图时无法确认点击和键盘操作。请使用测试数据，分享报告前移除个人信息和内部地址。

## 使用范围与参与方式

三种客户端尚未逐一实测。参见[审查记录](REVIEW.md)、[贡献说明](CONTRIBUTING.md)。

## 开源许可

本项目中有权授权的指南、模板、示例与说明采用 [MIT 许可证](LICENSE)。允许商用、修改和闭源分发。复制或分发全部或实质性部分时，请保留版权声明和许可声明。独立分发指南文件夹时，保留其中的 [LICENSE](design-system-review/LICENSE)。

项目按现状提供。第三方品牌、文档及素材的权利归属和反馈方式见[来源与权利说明](NOTICE.md)。使用本指南不会自动改变你自己项目的许可。
