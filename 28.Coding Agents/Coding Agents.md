# Appendix G: Coding Agents 编程智能体

> 来源为本目录《编程智能体Coding-Agents.html》。本文按主题整理概念、案例、实现与分工，示例按源材料版本保留。

## 1. 从生成代码到协作交付

HTML 讲义以学生成绩管理系统作教学故事。自然语言可以帮助快速搭建原型，后续还需理解数据结构、并发写入、异常处理、测试和维护要求。

课程围绕生成、编排和判断展开。生成将目标变成初稿，编排安排角色与交接，判断负责架构取舍、质量验收和最终合入。

讲义提及 Google 与微软的 AI 辅助编码比例，用于说明产业背景，HTML 中的计数动画目标为 30。该数字属于讲义转述，本文未独立核验其统计口径。课堂投票的初始计数为零，是交互控件的初始状态。

## 2. 三项协作原则

| 原则 | 讲义提出的做法 |
| --- | --- |
| 人类主导编排 | 人确定目标与优先级，拆分任务，准备上下文，并验收产物 |
| 重视上下文 | 提供相关代码、外部文档、目标、约束与验收标准 |
| 直接模型访问 | 讲义主张缩短信息传递链路，减少上下文截断或转述造成的损失 |

上下文准备需要让模型了解项目真实模式。讲义介绍任务目录，按任务打包材料，支持复现、审查和交接。

~~~text
task-context/
├─ 01_BRIEF.md
├─ 02_CODE/
└─ 03_DOCS/
~~~

简报保存目标、验收标准与风格，代码目录提供相关实现，资料目录保存 API 文档及设计稿。

## 3. 五类专职智能体

HTML 的角色卡片通过脚本展开说明。以下合并其静态内容与动态内容。

| 角色 | 输入与任务 | 交付要求 |
| --- | --- | --- |
| 脚手架智能体 | 根据规格和现有代码模式生成结构、接口与功能 | 与需求及项目风格一致 |
| 测试工程师智能体 | 读取实现和测试约定，编写单元、集成、端到端测试 | 覆盖必要行为及边界情况 |
| 文档智能体 | 从函数、类、API 与仓库材料生成说明 | 清楚说明参数、返回值和使用示例 |
| 优化智能体 | 查找性能瓶颈和可读性问题 | 提出具体修改并解释依据 |
| 流程智能体 | 先全面批评，再反思筛选意见 | 给出简洁、按优先级排列的可执行结论 |

角色提示包括 Role、Context、Task、Done。各角色可以由同一模型接收不同提示与材料实现。

### 角色提示节选

~~~text
实现
Based on the requirements in 01_BRIEF.md and the existing patterns
in 02_CODE/, implement the feature.

测试
For the code provided in 02_CODE/, write a full suite of unit tests
using pytest. Cover all edge cases.

文档
Generate markdown documentation for the API endpoints defined in
the provided code. Include request/response examples and explain each parameter.

优化
Analyze the provided code for performance bottlenecks or areas
that could be refactored for clarity. Propose specific changes with explanations.

评审
First, perform a detailed critique of the changes.
Second, reflect on your critique to provide a concise, prioritized summary.
~~~

## 4. 批评与反思示例

讲义展示一个简单的成绩保存函数。

~~~python
def save_grades(rows, path):
    f = open(path, "w")
    for r in rows:
        f.write(str(r))
    return True
~~~

评审需检查资源释放、文件编码、格式是否可回读、异常如何传播，以及返回值能表达什么。这个函数在写入失败时会抛出异常，成功返回 True，对调用方的结果表达较粗略。

讲义的反思环节把资源和异常处理、数据序列化列为优先项，建议采用上下文管理与 CSV / JSON 等格式。风格和文档建议可以按任务影响安排后续处理。

## 5. 可复现的工程流程

| 实践 | 讲义中的建议 |
| --- | --- |
| 模型接入 | 配置多个模型用于比较，并妥善管理密钥 |
| 上下文编排 | 用 context.toml 描述文件、目录与 URL 的打包范围 |
| 提示版本管理 | 在 prompts 目录维护 reviewer、tester 等角色说明 |
| Git Hooks | 在 pre-commit 等入口触发评审并输出摘要 |

提交演示按 staged changes、pre-commit、Reviewer、Critique、Reflection、终端摘要依次推进。HTML 脚本使用预设日志模拟过程，包括六项问题和两项高优先级结论，并显示提交通过。真实工程需单独配置执行器、审查结果与是否阻断提交的判定。

## 6. 人类开发者的职责

- 保持架构所有权，明确任务目标和长期取舍。
- 将提示写成包含背景、约束和验收标准的交接简报。
- 检查实现、测试和评审产物后决定是否合入。
- 通过迭代补充资料、反馈和反例，持续修订方案。

讲义把成长路径概括为生成代码、管理上下文、组织多角色交接，以及承担架构与验收。教学中的餐厅类比将人类编排者对应厨师长，将实现、测试、文档、优化与评审对应不同岗位，用来解释交接关系。

## 7. 科研与人的定位讨论

课程提出关于问题定义、机器生成假设、理解和认知外包的讨论。人类可承担提问、证据判断和价值取舍等职责。

“人类智力金字塔”互动是讲义标注的观点推演。脚本按五步展示头部产出的价值、中部标准化工作受影响、底层重复执行被自动化、头部内容参与模型改进，以及竞争向头部集中。这些陈述作为课堂讨论观点保留。

## 8. 原有参考材料

原 Markdown 列出的参考材料保留如下。

1. 《Agentic Design Patterns》附录 G。
2. Karpathy 的 vibe coding 推文，2025 年 2 月 2 日，作为术语原始语境。
3. Anthropic《Building Effective Agents》，2024 年 12 月 19 日。
4. 冯骥《后 AI 时代最重要的问题》，2026 年 11 月 27 日，原笔记将其关联至金字塔讨论。
5. Kuhn《科学革命的结构》，1962 年，作为范式转移概念的阅读材料。

## 小组成员与分工

- 令狐俊杰：PPT 制作、课程讲解
- 吴先帅：PPT 制作、讲稿修订
- 刘正茂：讲稿修订、参与试讲
- 夏景琦：课堂流程设计
- 吴梦成：课程材料收集

原始材料：[[编程智能体Coding-Agents.html]]
