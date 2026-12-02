# Appendix C: Quick Overview of Agentic Frameworks 智能体设计与开发框架速览

> 来源为本目录《第24组.pptx》。本文按主题整理概念、案例、实现与分工，示例按源材料版本保留。

## 1. 用课程问答理解编排

学生询问期末作业截止时间。课件中的课程公告显示 11 月 29 日 23:59，第十二周作业，课程大纲显示 12 月 1 日 23:59，期末作业。示例需要先核对资料指向的任务及时间，存在冲突时交老师确认。日期沿用教学材料。

资料一致时可直接生成附出处的答案，缺资料时更换关键词重查，冲突时保留证据并请求确认。框架承担步骤连接、状态传递、分支与角色协调等工作。

### 智能体的四个模块

| 模块 | 课程助手中的作用 |
| --- | --- |
| Profile | 规定助教身份和课程事务范围 |
| Memory | 保存对话历史 |
| Planning | 安排检索公告、核对大纲等步骤 |
| Action | 检索、读取文件及调用服务 |

ReAct 以行动获得观察，再依据观察更新下一步判断。随着流程变复杂，需要明确状态存放位置、失败后的返回路径，以及不同角色的职责和交接。

## 2. LangChain 与 LCEL

RAG 依次取得相关资料、将原文加入提示、生成有出处的回答。LCEL 可以连接提示模板、模型和输出解析器。

~~~python
from langchain_core.prompts import ChatPromptTemplate
from langchain_core.output_parsers import StrOutputParser
from langchain_openai import ChatOpenAI

prompt = ChatPromptTemplate.from_messages([
    ("system", "你是课程助教，只依据资料回答并注明出处。"),
    ("human", "问题：{question}\n资料：{context}"),
])
model = ChatOpenAI(model="gpt-4o-mini", temperature=0)
parser = StrOutputParser()

# question 和 retriever 由应用准备。
context = retriever.invoke(question)
chain = prompt | model | parser
answer = chain.invoke({"question": question, "context": context})
~~~

课件这段链采用固定顺序，检索在链外完成。需要换词重查、等待人工或保存恢复点时，应额外设计相应控制与状态机制。

## 3. LangGraph 状态图

LangGraph 用节点表达处理步骤，用边表达执行方向，用共享状态承载问题、公告、大纲、校验结果与答案。节点返回字段更新，框架将其合并到状态中。

~~~python
from typing import TypedDict

class State(TypedDict):
    question: str
    notice: str
    outline: str
    status: str
    answer: str

def route(state: State) -> str:
    if state["status"] == "ok":
        return "answer"
    if state["status"] == "conflict":
        return "confirm"
    return "retry"
~~~

示例读取公告和大纲后校验，一致进入回答，冲突进入确认，缺失则回到检索。课件以 `StateGraph`、`add_node`、`add_edge`、`add_conditional_edges` 描述构建过程，再 `compile()` 和 `invoke()`。教学片段省略了部分节点、初始化与工具实现。

`interrupt` 用于暂停等待确认，配合 checkpointer 保存状态以支持恢复。回边提供再次执行的路径，应用仍需设置停止条件和重试范围。节点内部也可使用 LCEL 链。

## 4. Google ADK 工作流

| 组件 | 组织方式 | 示例 |
| --- | --- | --- |
| SequentialAgent | 子智能体按顺序执行 | 查公告、读大纲、生成答复 |
| ParallelAgent | 多个任务并行后汇合 | 同时检索公告、大纲和群聊 |
| LoopAgent | 重复子流程并检查退出条件 | 资料缺失时调整检索 |
| LlmAgent | 通过指令、模型和工具处理任务 | 从公告提取截止时间 |

`output_key` 将输出写入会话状态，后续指令可以引用状态字段。以下为课件的结构节选，`search_tool` 和 `read_outline` 需由应用提供。

~~~python
from google.adk.agents import LlmAgent, SequentialAgent

read_notice = LlmAgent(
    name="read_notice",
    model="gemini-2.0-flash",
    instruction="从课程公告里找出作业截止时间。",
    tools=[search_tool],
    output_key="notice",
)
write_answer = LlmAgent(
    name="write_answer",
    model="gemini-2.0-flash",
    instruction="比较 {notice} 和 {outline}：一致就回答；"
                "不一致就说明冲突，建议找老师。",
)
root = SequentialAgent(
    name="course_qa",
    sub_agents=[read_notice, read_outline, write_answer],
)
~~~

三步顺序编排说明数据如何向后传递。若要停下来等待老师并恢复，需要配置人工介入流程。

## 5. CrewAI 角色协作

| 对象 | 主要配置 |
| --- | --- |
| Agent | role、goal、backstory、tools |
| Task | description、expected_output、agent、context |
| Crew | agents、tasks、process |
| Process | 顺序执行或层级管理 |

课件安排检索员取得两个日期与出处，再交撰稿员形成回复。任务通过 `context=[task1]` 传递前序产物，组队后调用 `crew.kickoff()`。层级模式增加任务管理和结果检查职责，人工确认需配置对应机制。

## 6. 四种方式的对照与选型

| 框架 | 课件强调的抽象 | 状态传递 | 适用需求 |
| --- | --- | --- | --- |
| LangChain | 组合处理链 | 组件输入输出 | 固定处理顺序 |
| LangGraph | 显式节点、边与路由 | 共享状态 | 回路、条件分支、人工暂停与恢复 |
| Google ADK | Agent 与工作流组件 | Session、State、output_key | 多轮交互与顺序、并行、循环协作 |
| CrewAI | 角色、任务与团队 | 任务上下文 | 按岗位分工组织产物 |

课件先比较流程是否固定，再考虑角色协作、重试与人工确认。课程问答案例需要处理冲突与回路，因此着重展示 LangGraph。选择之前先列状态字段和评测用例，有助于明确要由框架承担的责任。

## 7. AutoGen 与 MetaGPT

AutoGen 以可对话的智能体及消息轮次组织协作，课件列出 send、receive、generate_reply 等接口，管理者协调发言，执行反馈可以回到对话。

MetaGPT 用 SOP 和中间文档约束交接，产品经理、架构师、工程师与 QA 等角色产出需求、设计和任务清单，下游按约定结构使用。

课件引用智能体综述、ReAct、RAG、AutoGen、MetaGPT 论文，以及 LangChain、LangGraph、Google ADK 和 CrewAI 文档。本文按课件版本整理示例，未连接模型服务执行。


## 小组成员与分工

- 田力：研读内容并汇报前两部分
- 黄猛：研读内容并汇报后两部分
- 任为：查找资料，制作前两部分 PPT
- 彭丽：查找资料，选定 PPT 框架，制作、修改并整合全稿，统筹与开场
- 王天旭：查找资料，制作后两部分 PPT

原始材料：[[第24组.pptx]]
