# Design System & Visual Review

一个可移植的 Agent Skill，让 AI 不只是生成一个能运行的界面，还能遵循项目的设计语言，并在实际渲染结果中查找和修复问题。

## 核心方法
- 选择一个主设计体系；参考 Apple HIG、Material 3、Fluent 2、Carbon、Atlassian、Ant Design 中最适合项目的原则。不混搭六套视觉风格。
- 创建项目自己的 DESIGN.md，复用实际代码中的语义 Design Tokens 和组件。
- 验证真实界面：对比截图、交互状态、不同屏幕尺寸与无障碍；不会把编译通过误认为视觉验收成功。
- 小游戏、移动端有独立指引，保留原创视觉与原有玩法。
- 仅审查时不修改源代码；实施时改动限定在用户请求范围内。

## 安装

复制仓库中的整个 `design-system-review/` 文件夹：

| 客户端 | 项目级目录 | 全局目录 |
|---|---|---|
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Google Antigravity | `.agents/skills/` | `~/.agents/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |

重新打开项目，检查 Skill 是否可用；不同客户端版本可能需要刷新。也可以让 Agent 自行按官方说明安装此仓库中的 Skill 文件夹。

### 使用示例
- “使用 design-system-review，检查当前项目的界面，生成适用的 DESIGN.md，统一 tokens 并截图验收。保留业务逻辑。”
- “使用 design-system-review，仅做视觉和交互审查，不修改代码。按严重程度列出有证据的发现。”
- “使用 design-system-review，优化卡牌战斗 HUD，保持游戏原有玩法，验证实际手机视口。”

## 目录

```
design-system-review/
  SKILL.md                     # 核心工作流
  agents/openai.yaml           # Codex UI 元数据
  references/
    systems.md                 # 六套规范选型及官方来源
    tokens.md                  # 设计 tokens 和视觉细节
    game-mobile.md             # 游戏与移动端
    acceptance.md              # 实际渲染与交互验收
  assets/DESIGN.template.md    # 项目可填写的设计规范
```

完整官方参考链接在 Skill 内。客户端说明：[Codex](https://developers.openai.com/api/reference/cli)、[Claude Code](https://code.claude.com/docs/en/skills)、[Antigravity](https://antigravity.google/docs/skills/)。

本 Skill 是对公开设计规范的原创方法整理，非相关厂商官方产品，不含厂商品牌资产或第三方执行脚本。不要求联网或安装额外依赖；在具体项目中才会产生 DESIGN.md、tokens 和截图。验证状态详见 REVIEW.md。
