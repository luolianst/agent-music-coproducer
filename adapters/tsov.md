# `tsov` 原生适配（完整闭环模式）

当环境接入了 `tsov` 的原生工作台与 MCP 工具时，优先发挥它的独特优势：**命令层读写 + 原生撤回回档 + 无头局部/分轨渲染 + 电平分析**，真正跑通“改完即听、新鲜耳朵 `/review`、不满意秒撤”的完整闭环。

## 1. 动作与数据红线

- 所有工程修改**必须经由 `tsov` 命令层 / MCP 工具**（例如 `open_project`、`project_status`、`load_score`、`edit_score`、`write_notes`、`set_track_mix`、`set_automation`、`manage_routing`、`freeze_track`、`set_instrument_param`、`load_instrument_preset` 等）。
- **禁止旁路直写**工程 JSON 或曲谱文件，以免绕过历史记录、校验与工作台同步。

## 2. 顺应 `tsov` 机制的工作法

1. **直接就地修改，善用原生撤回**
   - `tsov` 内置 `undo` / `redo` / `rollback` 与 `list_history` 历史机制。
   - **默认直接在原工程修改、让用户在工作台试听**，不要惯性绕道“新建测试工程/副本 → 导出 → 再合并”，那既浪费上下文又违背音乐编曲直觉。
   - 仅当用户明确要求并行对比多版大改方案时，才另建对照分支/副本。
2. **用局部/分轨渲染支撑客观核验与 `/review`**
   - 需要定位单轨问题或验证改动时，优先调用局部或分轨 `render_wav` 与 `analyze_levels`，先核实**确实出声、无异常静音、无削波/True Peak 越线**。
   - 播控与区间试听可按当前版本能力调用 `workbench_control` / `workbench_status`（如目标版本未提供，坦白说明并改走文件试听）。
   - 用户触发 `/review` 时，把渲染好的音频交由干净上下文子代理盲听，主会话再用 `load_score` / `project_status` / `analyze_levels` 做客观核验与“谱面 vs 音源”归因。

## 3. 实战注意事项

- **工具返回成功 ≠ 实际出声**：换音源、加新轨、冻结或导出后，务必以 `analyze_levels` 电平或实际听感核验，警惕漏轨、音色未预热、低音误触 keyswitch 静音等问题。
- **遇到人工环节立即停下交给人**：如免费鼓/采样插件弹出授权界面需要手动点击解锁、或宿主窗口异常卡死，直接清楚告诉用户哪一步需要介入，不陷入盲目死循环重试。
- **先看能力再承诺**：不同版本的 `tsov` 暴露的工具和写入权限（如 `--allow-write`）可能不同；缺少写权限时自动退回只读分析与建议模式，不要假装改写成功。
