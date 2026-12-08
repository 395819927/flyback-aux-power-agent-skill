# Agent Skill 包（待开发）

本目录将存放提供给 AI Agent 宿主加载的 Skill 包。结构为规划稿，开发中可按实际情况调整；调整后同步 README、`docs/portability.md` 与根目录结构说明。

## 规划结构

```text
skill/
├── SKILL.md          # Skill 主文件：何时使用、流程、命令入口、失败处理
├── calc/             # 确定性计算引擎（30+ 关键参数、公式、手册出处）
├── templates/        # 拓扑模板、原理图模板、期望网表生成
├── parts/            # 器件参数库、降额规则、候选料库
└── scripts/          # 环境自检、运行器、证据采集
```

## 验收要求

- 通过 `lceda-pro doctor` 自检后才开始设计。
- 计算由脚本完成，模型只负责录入、解释与编排；每个结果附公式、输入值、手册出处。
- 每步输出可复现证据；失败时给出可执行建议，不产出残缺工程。
- 支持至少一家模型厂商，记录模型名称与版本（见 `docs/model-compatibility.md`）。
- 不把计划能力写进 SKILL.md 的功能说明。

## 待确认

- Skill 宿主与安装方式（DeepSeek Harness / ZCode / WorkBuddy / 其它）。
- 是否需要同时提供 MCP 或 Workflow 形态。
