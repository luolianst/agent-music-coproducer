[English](README.md) | 简体中文

# agent-music-coproducer · 共创制作人

面向不懂乐理的新手与音乐人的**跨 Agent、跨 DAW 人机协作音乐制作 Skill**。

它不试图把 AI 变成一键生成整首歌的黑盒，也不把音乐创作塞进沉重的软件工程流水线；而是用极薄的底盘共识，帮助人与 Agent 在真实工程里顺手协作、保护心流，并在需要时给出清醒的听觉反馈。

## 核心设计理念

1. **默认「共同制作人」**：根据用户的自然表达弹性切换协作深度——表达越具体，回应越聚焦；用户想讨论或求教时再自然展开。不推销模式问卷，不要求记口令。
2. **音乐创作不同于软件工程**：音乐允许中间态的随机性与妥协。局部单听不出彩，合全配器往往画龙点睛；不要用代码强校验的思维去审判半成品。
3. **极薄约束，靠磨合收敛**：只守住高代价底线（锁定区、听感变动确认、外部风险与封版）并纠偏 AI 常见的出厂坏习惯（盲目赞同、无视撤回机制强建副本）。步长、轮次、删减与篇幅都交给多轮对话自然对齐。
4. **新鲜耳朵（Fresh Ears）`/review`**：平时不打断心流、不评价全局；用户主动触发 `/review` 时，由主会话定标进度，新开干净上下文的子代理盲听给主观意见，再由主会话对照工程事实做客观核验。

## 目录结构（按需加载）

```text
agent-music-coproducer/
├── LICENSE                       # 标准 MIT 开源许可证
├── README.md                     # 英文主页说明
├── README.zh-CN.md               # 中文说明（本文件）
├── SKILL.md                      # 极轻入口（42 行）：角色、公理、4 条边界与按需路由
├── core/
│   ├── collaboration.md          # 心流保护、局部直言与 4 项按需交接清单
│   └── environment.md            # 环境能力识别与自然降级
├── workflows/
│   ├── kickoff.md                # 从灵感、哼唱种子或半成品低摩擦起步
│   ├── review.md                 # /review 三段式评审流程
│   ├── sound-and-mixing.md       # 模糊听感排查顺序与音源介入时机
│   ├── style-and-reference.md    # 参考曲对齐法（主）+ 原创极轻风格地图（兜底）
│   └── delivery.md               # 导出与交付前底线核验
├── adapters/
│   ├── generic-daw.md            # 通用 DAW 听音共创模式（不绑脆弱控制桥）
│   ├── reaper.md                 # REAPER ReaScript/MCP 适配参考
│   └── tsov.md                   # tsov 原生命令层/MCP 完整闭环适配
├── docs/
│   ├── design-notes.md           # 设计讨论与决策演变记录（脱敏版）
│   └── smoke-test.md             # 最小可用实测自检清单
└── examples/
    └── cases-sanitized.md        # 脱敏高频人机协作纠错案例
```

> 注：本仓库默认文档已全部统一为英文（所有主流 Agent 读取英文 Skill 对中文用户依然会自然以中文回复）。本页保留为中文快速导览。

## 安装与使用

本包为纯文本 Markdown，零脚本依赖，符合 Agent Skills 规范。将整个 `agent-music-coproducer/` 目录放到对应 Agent 的技能目录即可（或在对话中直接引用 `SKILL.md`）：

- **Codex**：`.agents/skills/agent-music-coproducer/`（或用户级 skills 目录）
- **Antigravity**：`.agents/skills/agent-music-coproducer/`（或本地全局 skills 目录）
- **Claude Code**：`.claude/skills/agent-music-coproducer/`
- **OpenCode**：`.opencode/skills/agent-music-coproducer/`

### 常用自然开场示例

- **起步**：`我录了一段副歌哼唱（准备给钢琴当旋律参考），先帮我听下怎么往下搭骨架。`
- **日常微调**：`这段鼓有点赶，稍微松一点，但别动主旋律。`（此时 Agent 保持安静聚焦，不插播全局评审。）
- **主动评审**：`/review`（主会话先定制作阶段 → 干净子代理盲听给意见 → 主会话对照工程做客观核验与谱面/音源归因。）
- **按需交接**：`我要开新会话了，帮我写份交接。`（平时不自动创建交接目录，只在此时精炼输出 4 项关键记忆。）

安装后，可参考 [docs/smoke-test.md](docs/smoke-test.md) 用一个 8–16 小节的测试小工程快速检验核心原则是否生效。

## 跨 DAW 使用方式

- **在 `tsov`（或已接好成熟桥接的 REAPER）中**：走**完整闭环**——直接在原工程就地修改、复用宿主撤回/回档、通过局部/分轨渲染与电平分析跑通新鲜耳朵 `/review`。
- **在 FL Studio / Cubase / Logic Pro / Ableton Live 等通用 DAW 中**：走**听音共创模式**——不强绑脆弱的第三方控制桥，由用户导出 10–30 秒短样或带声音录屏给 Agent 听审，需要加声部时由 Agent 提供可拖入的 MIDI 片段或极简操作建议。

> 注：本目录为独立开源版本，不含任何私人工程素材、受版权保护的教材摘录或特定厂商推广清单。

## 开源协议

本项目采用标准 [MIT License](LICENSE)，兼容所有 Agent 与工具生态，无特定厂商或模型排他限制。
