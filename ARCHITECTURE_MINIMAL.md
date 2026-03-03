# vERL 最精简开发架构（排除 examples/docs/tutorial）

> 目标：给出可支撑后续二次开发的**核心代码树**与**基本组件职责**。  
> 范围：仅包含 `verl/` 主包与少量必要工程文件，不包含 `examples/`、`docs/`、教程与镜像脚本。

## 1) 建议保留的最小目录树

```text
verl/
├── __init__.py
├── version/                    # 版本信息
├── trainer/                    # 训练编排入口（算法训练主流程）
│   ├── config/                 # 配置定义与默认配置
│   └── ppo/                    # PPO/GRPO 等主训练循环
├── workers/                    # 分布式 Worker 抽象与实现
│   ├── actor/                  # 策略模型训练/推理 worker
│   ├── critic/                 # 价值模型 worker
│   ├── rollout/                # rollout/采样 worker
│   ├── reward_manager/         # 奖励聚合与管理
│   ├── sharding_manager/       # FSDP/Ulysses 等切分管理
│   ├── engine/                 # 训练/推理后端适配（fsdp/megatron/vllm/sglang...）
│   └── config/                 # worker 侧配置
├── single_controller/          # 单控制器与调度层（含 ray 后端）
│   ├── base/
│   └── ray/
├── models/                     # 模型结构与适配（llama/qwen2/transformers/mcore）
├── interactions/               # 与环境/数据交互逻辑
├── checkpoint_engine/          # 断点保存与恢复
├── utils/                      # 公共基础能力（日志、设备、tokenizer、profiling 等）
└── protocol.py                 # 训练过程核心数据协议（DataProto 等）
```

## 2) 最小组件分层（按依赖方向）

1. **协议层（Protocol）**  
   - `protocol.py` 统一 batch / DataProto / 张量容器语义。  
   - 目标：确保 trainer 与 worker 之间的数据结构稳定。

2. **运行时层（Controller + Workers）**  
   - `single_controller/` 负责 worker 生命周期、资源放置、远程调用。  
   - `workers/` 负责 actor/critic/rollout/reward 的职责拆分与执行。

3. **算法编排层（Trainer）**  
   - `trainer/` 串联 rollout → reward → 优化更新 → checkpoint。  
   - 新算法开发优先从这里扩展（如新增 trainer 子模块）。

4. **模型与后端层（Models + Engine）**  
   - `models/` 放模型定义/适配逻辑。  
   - `workers/engine/` 对接 FSDP/Megatron/vLLM/SGLang 等后端。

5. **基础设施层（Utils + Checkpoint）**  
   - `utils/` 放通用工具，避免算法代码重复造轮子。  
   - `checkpoint_engine/` 保证训练可恢复与迁移。

## 3) 后续开发的最小扩展点

- **新增算法**：优先在 `trainer/` 下新建子目录，复用现有 worker 协议。  
- **新增模型**：在 `models/` 增加适配，并在对应 engine 接入。  
- **新增执行后端**：扩展 `workers/engine/`，保持 worker 接口不变。  
- **新增奖励逻辑**：优先扩展 `workers/reward_manager/`，避免侵入 trainer 主循环。

## 4) 可选剔除（若你只做核心训练开发）

以下目录可按需视为“非最小集”：

- `verl/experimental/`：实验特性，快速迭代，不建议作为稳定依赖。
- `verl/tools/`：工具调用与外部工具生态，非基础 RL 训练必需。
- `verl/model_merger/`：模型合并工具，通常在离线阶段使用。
- `verl/third_party/`：第三方补丁/镜像代码，按依赖场景保留。

---

如果你要进一步落地到“可运行最小子仓（minimal runnable subset）”，建议下一步基于这个树再补一份：

- 必需 `requirements` 子集
- 最小启动脚本入口
- 最小 CI（import + 单测 smoke）

