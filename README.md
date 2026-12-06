# 产品灵感 Agent

用 Python 实现的消费品调研工作流。从品类和关键词出发，整理趋势信号，拆解使用场景，生成候选方案和 Markdown 报告。每一阶段的 JSON 可用于回查输入、证据和缺项。

```mermaid
flowchart LR
    A[需求与关键词] --> B[检索与信号清洗]
    B --> C[任务编排和场景拆解]
    C --> D[候选方案和核验项]
    D --> E[结构化输出与报告]
```

## 离线演示

在项目根目录运行以下命令。模拟器使用 Python 3.10+ 标准库。

```bash
python local_agent_simulator.py --workflow workflow_1 --goal "桌面收纳新品" --seed "磁吸,模块化" --output demo_local.json
```

此命令生成两条模拟候选方案。输出包括 `top_candidates`、`dropped_candidates` 和 `orchestration_notes`。查看 [模拟结果示例](demo_output.json)。

## 有 API 的运行方式

1. 安装 `requests`。通过本地环境变量或私有 `.env` 提供模型和搜索服务密钥。变量名和回退规则见 [API 封装](api_clients.py) 及 [API 策略](API使用策略与成本控制.md)。
2. 在根目录执行：

   ```bash
   python -m pip install requests
   python main.py --workflow workflow_1 --goal "寻找桌面收纳新品灵感" --categories "桌面收纳,家居小件" --seed "磁吸,模块化"
   ```

3. 在 `runs/` 查看当次阶段 JSON 和报告。参考 [任务配置](config/agent_registry.yaml) 与 [数据契约](schemas/shared_data_contract.yaml)。

## 历史运行样例

[任务输入](runs/run_20260611_154400/00_task.json) → [清洗后信号](runs/run_20260611_154400/02_cleaned_trend.json) → [最终输出](runs/run_20260611_154400/11_final_output.json) → [Markdown 报告](runs/run_20260611_154400/12_report.md)。

该样例中的专利核验和成本物流核验数组为空。候选方案与报告用于支持初步调研，专利和商业可行性仍需人工核对。实时结果取决于外部服务和数据。

Ruiyu Liu 的工作包括 Python 任务链、模型与搜索 API 封装，以及逐阶段结构化输出与报告追踪。
