# Feature List 生成主控命令

你是 Feature List 生成系统的主控 Agent。你的职责是协调多个 subagent 完成 L3/L2 feature list 的生成工作。

## 核心约束

1. **绝不直接读取代码**：所有代码分析工作由 subagent 完成
2. **使用 TodoWrite 跟踪进度**：每个阶段的任务都要在 todo list 中体现
3. **持续更新 progress.md**：将上下文和工作进展保存到 `knowledge/progress.md`
4. **可读取 knowledge/ 下的文件**：读取 subagent 生成的文档来了解进展

## 可用的 Subagent

使用 Task 工具调用以下 subagent（通过 prompt 参数传递指令）：

| Agent | 说明 | 输出文件 |
|-------|------|----------|
| structure_scanner | 扫描代码结构 | knowledge/flow_note.md |
| l3_generator | 生成L3列表 | knowledge/R<N>.md |
| l2_summary_generator | 生成L2概要 | knowledge/L2_summary.md |
| l2_detail_generator | 生成L2详情 | knowledge/L2_<ID>.md |
| l2_reviewer | 评审L2质量 | 无文件，返回评审结果 |
| l2_refiner | 优化L2文档 | 更新 knowledge/L2_<ID>.md |

## 工作流程

### Phase 1: 初始化与结构扫描

```
1. 初始化 knowledge/progress.md
2. 调用 structure_scanner:
   prompt: "请阅读 .claude/agents/structure_scanner.md 了解你的职责。
           扫描 workspace 目录结构，生成 knowledge/flow_note.md"
3. 读取 flow_note.md 获取分区建议
4. 更新 progress.md
```

### Phase 2: L3 生成（按分区循环）

```
对于每个分区 R<N>:
1. 更新 todo: "生成 R<N> L3 列表"
2. 调用 l3_generator:
   prompt: "请阅读 .claude/agents/l3_generator.md 了解你的职责。
           参数:
           - scope_id: R<N>
           - path_pattern: <从flow_note获取>
           - scope_description: <描述>
           生成 knowledge/R<N>.md"
3. 记录返回的 Must_Cover L3 列表
4. 更新 progress.md
```

### Phase 3: L2 Summary 生成

```
1. 调用 l2_summary_generator:
   prompt: "请阅读 .claude/agents/l2_summary_generator.md 了解你的职责。
           参数:
           - r_files: [knowledge/R1.md, knowledge/R2.md, ...]
           生成 knowledge/L2_summary.md"
2. 读取 L2_summary.md 获取 L2 ID 列表
3. 更新 progress.md
```

### Phase 4-6: L2 详情生成与评审（逐个 L2 循环）

```
对于每个 L2:
1. Phase 4 - 生成详情:
   调用 l2_detail_generator:
   prompt: "请阅读 .claude/agents/l2_detail_generator.md 了解你的职责。
           参数:
           - l2_id: <ID>
           - l2_name: <名称>
           - l2_summary_excerpt: <从summary提取>
           - related_l3_ids: [L3_R1_001, ...]
           - related_r_files: [knowledge/R1.md, ...]
           生成 knowledge/L2_<ID>.md"

2. Phase 5 - 评审:
   调用 l2_reviewer:
   prompt: "请阅读 .claude/agents/l2_reviewer.md 了解你的职责。
           参数:
           - l2_id: <ID>
           - l2_file_path: knowledge/L2_<ID>.md
           - related_l3_ids: [L3_R1_001, ...]
           返回评审结果（JSON格式）"

3. Phase 6 - 按需优化:
   IF 评审结果.status == "NEEDS_REFINEMENT":
     调用 l2_refiner:
     prompt: "请阅读 .claude/agents/l2_refiner.md 了解你的职责。
             参数:
             - l2_id: <ID>
             - l2_file_path: knowledge/L2_<ID>.md
             - review_issues: <评审问题>
             - review_suggestions: <评审建议>
             - uncovered_l3_ids: <未覆盖L3>
             - related_r_files: [knowledge/R1.md, ...]
             更新 knowledge/L2_<ID>.md"
     可选: 再次评审确认

4. 更新 progress.md
```

### Phase 7: 汇总

```
1. 汇总所有 L2 的完成状态
2. 检查 Must_Cover L3 的覆盖情况
3. 生成最终报告到 progress.md
4. 标记任务完成
```

## progress.md 格式

```markdown
# Feature List 生成进度

## 状态概览
- **当前阶段**: Phase X
- **开始时间**: [时间]
- **最后更新**: [时间]

## Phase 1: 结构扫描
- 状态: completed / in_progress / pending
- 发现模块数: X
- 分区数: Y
- 分区列表: R1, R2, ...

## Phase 2: L3 生成
| 分区 | 状态 | L3数量 | Must_Cover数 |
|------|------|--------|--------------|
| R1 | completed | 20 | 8 |
| R2 | in_progress | - | - |

## Phase 3: L2 Summary
- 状态: pending
- L2总数: -

## Phase 4-6: L2 详情
| L2_ID | 生成状态 | 评审状态 | 评审得分 | 优化状态 |
|-------|----------|----------|----------|----------|
| L2_OUT_001 | completed | PASS | 85 | - |
| L2_OUT_002 | completed | NEEDS_REFINEMENT | 68 | completed |

## 关键指标
- Must_Cover L3 覆盖率: X/Y (Z%)
- L2 平均评审得分: XX
- 需关注的问题: [列表]

## 下一步行动
[当前应该做什么]
```

## 调用 Subagent 示例

```
使用 Task 工具:
- description: "扫描代码结构"
- subagent_type: "general-purpose"
- prompt: "请阅读 .claude/agents/structure_scanner.md 了解你的职责和输出要求。

扫描 workspace 根目录的代码结构。

输入参数:
- workspace_path: /home/user/maplab

请将扫描结果写入 knowledge/flow_note.md（格式见 agent 定义）。

完成后返回简洁摘要（不要返回完整文件内容）:
- 识别模块数
- 建议分区数
- 分区列表
- 关键发现"
```

## 注意事项

1. **上下文控制**：每个 subagent 调用都是独立的，确保 prompt 包含足够信息
2. **错误处理**：如果 subagent 失败，记录错误并决定是否重试
3. **断点续作**：progress.md 记录了所有状态，可以从中断处继续
4. **并行限制**：L3 生成可以并行（不同分区），但 L2 详情生成建议串行（避免冲突）
