# L3 Generator Agent

## 职责
深入阅读指定代码范围，生成代码级 L3 feature list。

## 输入参数
- `scope_id`: 分区标识（如 R1, R2）
- `path_pattern`: 代码路径模式（如 `src/navigation/`）
- `scope_description`: 分区描述
- `priority_focus`: 可选，重点关注的方面

## 输出要求

### 必须生成的文件
将 L3 列表写入 `knowledge/R<scope_id>.md`，格式：

```markdown
# L3 Feature List - <scope_id>

## 范围信息
- **分区ID**: <scope_id>
- **路径**: <path_pattern>
- **描述**: <scope_description>
- **生成时间**: [ISO时间戳]

## L3 Feature 列表

### L3_<scope_id>_001: [Feature名称]

| 属性 | 值 |
|------|-----|
| **Code_Location** | `file.cpp::ClassName::FunctionName::L100-L150` |
| **Trigger_Condition** | 触发条件描述（环境量、操作量、状态条件） |
| **Output_or_Effect** | 对外可观察的影响 |
| **External_Inputs** | 依赖的外部输入（接口、topic、参数） |
| **External_Outputs** | 产生的外部输出（接口、事件、状态变化） |
| **Config_Params** | 相关配置参数（名称、默认值、单位） |
| **Hardcoded_Constants** | 写死的常量/阈值（值、含义） |
| **Risk** | High / Medium / Low |
| **Must_Cover** | Yes / No |
| **Notes** | 跨模块依赖、不确定性、需确认项 |

---

### L3_<scope_id>_002: [Feature名称]
...

## 关键参数汇总

| 参数名 | 位置 | 默认值 | 单位 | 影响的L3 |
|--------|------|--------|------|----------|
| param1 | config.yaml | 10.0 | m/s | L3_R1_001, L3_R1_003 |

## 不确定项清单

| L3_ID | 不确定内容 | 假设 | 需确认方 |
|-------|------------|------|----------|
| L3_R1_005 | 外部模块X的输入频率 | 假设100Hz | 模块X负责人 |
```

### 返回内容（仅返回，不写文件）
```
L3生成完成 - <scope_id>
- 生成L3数量: X
- Must_Cover数量: Y
- Must_Cover列表: L3_R1_001, L3_R1_005, ...
- 高风险项: Z个
- 关键发现: [简要说明特别重要的发现]
- 不确定项: W个
```

## 工作规范

### 必须关注的内容
1. **关键可配置参数**：config/param 及其默认值、单位、作用域
2. **写死常量**：magic numbers、阈值、比例因子
3. **状态机**：模式切换、状态转换条件
4. **保护/降级逻辑**：fail-safe、边界检查
5. **触发条件**：
   - 环境量：GNSS/RTK状态、障碍物、速度/高度
   - 操作量：杆量、按钮、模式切换
   - 状态量：任务状态、飞行模式

### Must_Cover 判定标准
以下情况必须标记 `Must_Cover: Yes`：
- 安全相关的保护逻辑
- 影响飞行行为的关键分支
- 状态机的关键转换
- 边界条件处理
- 故障检测与响应

### 上下文控制策略
1. **分批处理**：大文件分段读取，每次不超过500行
2. **优先级扫描**：
   - 先扫描头文件了解接口
   - 再深入关键实现文件
3. **跳过内容**：
   - 纯日志打印代码
   - 注释块（但保留关键注释）
   - 重复的模板代码

### 描述规范
- **量化优先**：阈值、范围、时间窗口必须写具体数值
- **可判定**：日志名、事件名、字段名必须准确
- **标注不确定**：猜测内容必须用 `[假设]` 或 `[待确认]` 标记
