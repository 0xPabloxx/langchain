# LangChain 架构设计文档

> **文档版本**: 1.0.0
> **最后更新**: 2025-11-15
> **分析基于**: LangChain Monorepo (langchain-core 1.0.5, langchain-classic 1.0.0)
> **核心文件分析**: `runnables/base.py` (6,100 行), `language_models/chat_models.py`, 等

---

## 📑 目录

1. [架构概览](#架构概览)
2. [核心设计原则](#核心设计原则)
3. [Runnable 系统深度解析](#runnable-系统深度解析)
4. [分层架构详解](#分层架构详解)
5. [核心设计模式](#核心设计模式)
6. [数据流与控制流](#数据流与控制流)
7. [扩展机制](#扩展机制)
8. [性能优化设计](#性能优化设计)

---

## 架构概览

### 系统整体架构图

```mermaid
graph TB
    subgraph "应用层 Application Layer"
        APP[用户应用代码]
    end

    subgraph "高级抽象层 High-Level Abstractions"
        AGENTS[Agents<br/>代理系统]
        CHAINS[Chains<br/>链式调用]
        TOOLS[Tools<br/>工具集]
        RETRIEVERS[Retrievers<br/>检索器]
        MEMORY[Memory<br/>记忆系统]
    end

    subgraph "核心抽象层 Core Abstractions (langchain-core)"
        RUNNABLE[Runnable<br/>可组合单元 ⭐⭐⭐]
        CHAT_MODELS[BaseChatModel<br/>聊天模型接口]
        LLM[BaseLLM<br/>完成模型接口]
        EMBEDDINGS[Embeddings<br/>嵌入接口]
        VECTORSTORES[VectorStores<br/>向量存储接口]
        PROMPTS[Prompts<br/>提示模板]
        OUTPUT_PARSERS[OutputParsers<br/>输出解析器]
        MESSAGES[Messages<br/>消息系统]
    end

    subgraph "基础设施层 Infrastructure Layer"
        CALLBACKS[Callbacks<br/>回调系统]
        TRACERS[Tracers<br/>跟踪器]
        CACHE[Cache<br/>缓存层]
        RATE_LIMITER[RateLimiter<br/>速率限制]
        SERIALIZATION[Serialization<br/>序列化]
    end

    subgraph "集成层 Integration Layer"
        PARTNER_OPENAI[OpenAI]
        PARTNER_ANTHROPIC[Anthropic]
        PARTNER_GROQ[Groq]
        PARTNER_HF[HuggingFace]
        PARTNER_OTHERS[...]
    end

    subgraph "外部系统 External Systems"
        LLMS[LLM Providers<br/>GPT, Claude, etc.]
        VECTORDB[Vector Databases<br/>Chroma, Qdrant, etc.]
        APIS[External APIs<br/>Search, Tools, etc.]
        LANGSMITH[LangSmith<br/>监控平台]
    end

    APP --> AGENTS
    APP --> CHAINS
    APP --> TOOLS

    AGENTS --> RUNNABLE
    CHAINS --> RUNNABLE
    TOOLS --> RUNNABLE
    RETRIEVERS --> RUNNABLE
    MEMORY --> RUNNABLE

    RUNNABLE --> CHAT_MODELS
    RUNNABLE --> LLM
    RUNNABLE --> EMBEDDINGS
    RUNNABLE --> PROMPTS
    RUNNABLE --> OUTPUT_PARSERS

    CHAT_MODELS --> MESSAGES
    CHAT_MODELS --> CALLBACKS
    CHAT_MODELS --> TRACERS
    CHAT_MODELS --> CACHE

    EMBEDDINGS --> VECTORSTORES
    VECTORSTORES --> CACHE

    RUNNABLE --> RATE_LIMITER
    RUNNABLE --> SERIALIZATION

    CHAT_MODELS --> PARTNER_OPENAI
    CHAT_MODELS --> PARTNER_ANTHROPIC
    CHAT_MODELS --> PARTNER_GROQ
    CHAT_MODELS --> PARTNER_HF

    PARTNER_OPENAI --> LLMS
    PARTNER_ANTHROPIC --> LLMS
    PARTNER_GROQ --> LLMS
    PARTNER_HF --> LLMS

    VECTORSTORES --> VECTORDB
    TOOLS --> APIS
    TRACERS --> LANGSMITH

    style RUNNABLE fill:#ff6b6b,stroke:#333,stroke-width:4px
    style CHAT_MODELS fill:#4ecdc4
    style CALLBACKS fill:#ffe66d
    style TRACERS fill:#95e1d3
```

### 架构核心特点

1. **分层清晰**：从应用层到基础设施层，每一层职责明确
2. **高度抽象**：通过 `Runnable` 统一所有可组合组件
3. **可扩展性**：通过接口和插件机制支持无限扩展
4. **可观测性**：内置完善的跟踪和回调系统
5. **模块化**：monorepo 结构，模块独立但协同工作

---

## 核心设计原则

### 1. 组合优于继承 (Composition over Inheritance)

LangChain 的核心理念是通过**组合**来构建复杂系统，而不是深度继承。

**设计体现**：

- **Runnable Protocol**: 定义标准接口而非强制继承
- **管道操作符 `|`**: 声明式组合语法
- **RunnableSequence / RunnableParallel**: 组合原语

**示例**：

```python
# 通过组合而非继承构建复杂链
chain = (
    {"context": retriever, "question": RunnablePassthrough()}
    | prompt
    | llm
    | output_parser
)
```

### 2. 接口分离原则 (Interface Segregation)

每个抽象层都定义了最小化的接口，避免臃肿。

**核心接口**：

- **Runnable**: `invoke`, `batch`, `stream`
- **BaseChatModel**: 添加 `_generate`, `_agenerate`
- **Embeddings**: `embed_documents`, `embed_query`
- **VectorStore**: `add_documents`, `similarity_search`

### 3. 开闭原则 (Open/Closed Principle)

系统对扩展开放，对修改关闭。

**扩展点**：

- 通过继承 `BaseChatModel` 添加新的模型提供商
- 通过实现 `Runnable` 接口添加自定义组件
- 通过插件机制添加新工具

### 4. 依赖倒置原则 (Dependency Inversion)

高层模块不依赖低层模块，都依赖抽象。

**体现**：

- `langchain-classic` 依赖 `langchain-core` 的抽象
- 合作伙伴包依赖 `langchain-core` 而非具体实现
- 应用代码依赖接口而非实现类

### 5. 单一职责原则 (Single Responsibility)

每个模块、类都有明确的单一职责。

**模块职责**：

- **Runnable**: 定义可组合单元
- **Callbacks**: 处理生命周期事件
- **Tracers**: 跟踪和监控
- **Cache**: 缓存管理
- **Serialization**: 对象序列化

---

## Runnable 系统深度解析

`Runnable` 是 LangChain 架构的**核心基石**，所有可组合的组件都实现了这个接口。

### 核心源码分析

**文件位置**: `libs/core/langchain_core/runnables/base.py`
**代码行数**: 6,100 行（核心文件！）

#### Runnable 接口定义

```python
# libs/core/langchain_core/runnables/base.py:124-200
class Runnable(ABC, Generic[Input, Output]):
    """可以被调用、批处理、流式传输、转换和组合的工作单元。

    核心方法
    ========

    - **`invoke`/`ainvoke`**: 将单个输入转换为输出
    - **`batch`/`abatch`**: 高效地将多个输入转换为输出
    - **`stream`/`astream`**: 在生成时流式传输输出
    - **`astream_log`**: 流式传输输出和选定的中间结果

    内置优化
    ========

    - **批处理**: 默认情况下，batch 使用线程池并行运行 invoke()
      可以重写以优化批处理

    - **异步**: 带 'a' 前缀的方法是异步的
      默认情况下，它们使用 asyncio 的线程池执行同步方法
      可以重写以实现原生异步

    组合
    ====

    Runnable 对象可以声明式地组合在一起以创建链。

    任何以这种方式构造的链都会自动拥有同步、异步、批处理和流式支持。

    主要组合原语是 RunnableSequence 和 RunnableParallel。

    - **RunnableSequence**: 顺序调用一系列 runnable，一个的输出作为下一个的输入
      使用 `|` 操作符或传递列表给 RunnableSequence 来构造

    - **RunnableParallel**: 并发调用 runnable，为每个提供相同的输入
      使用序列中的字典字面量或传递字典给 RunnableParallel 来构造
    """

    # 抽象方法 - 子类必须实现
    @abstractmethod
    def invoke(self, input: Input, config: Optional[RunnableConfig] = None) -> Output:
        """同步调用此 Runnable"""
        ...

    # 默认异步实现 - 可重写以提供原生异步
    async def ainvoke(
        self, input: Input, config: Optional[RunnableConfig] = None
    ) -> Output:
        """异步调用此 Runnable（默认在线程池中运行同步版本）"""
        return await run_in_executor(
            config,
            self.invoke,
            input,
            config,
        )

    # 批处理方法
    def batch(
        self,
        inputs: list[Input],
        config: Optional[Union[RunnableConfig, list[RunnableConfig]]] = None,
        *,
        return_exceptions: bool = False,
        **kwargs: Any,
    ) -> list[Output]:
        """批量转换输入列表为输出列表

        默认实现：使用线程池并行运行 invoke()
        """
        # ... 实现细节

    # 流式输出方法
    def stream(
        self,
        input: Input,
        config: Optional[RunnableConfig] = None,
        **kwargs: Any,
    ) -> Iterator[Output]:
        """从单个输入流式传输输出"""
        # ... 实现细节

    # 组合操作符
    def __or__(
        self,
        other: Union[
            Runnable[Any, Other],
            Callable[[Any], Other],
            Callable[[Iterator[Any]], Iterator[Other]],
            Mapping[str, Union[Runnable[Any, Other], Callable[[Any], Other], Any]],
        ],
    ) -> RunnableSequence[Input, Other]:
        """通过 | 操作符组合 Runnable"""
        return RunnableSequence(first=self, last=coerce_to_runnable(other))

    # 还有更多方法：
    # - with_retry(): 添加重试逻辑
    # - with_fallbacks(): 添加备用方案
    # - with_types(): 添加类型信息
    # - with_listeners(): 添加监听器
    # - with_config(): 绑定配置
    # - bind(): 绑定参数
    # - assign(): 添加键
    # - pick(): 选择键
    # - pipe(): 组合
    # - ...
```

#### Runnable 的类型层次结构

```mermaid
classDiagram
    class Runnable~Input,Output~ {
        <<abstract>>
        +invoke(input, config) Output
        +ainvoke(input, config) Output
        +batch(inputs, config) List~Output~
        +abatch(inputs, config) List~Output~
        +stream(input, config) Iterator~Output~
        +astream(input, config) AsyncIterator~Output~
        +__or__(other) RunnableSequence
        +with_retry() RunnableRetry
        +with_fallbacks() RunnableWithFallbacks
        +with_config() RunnableBinding
    }

    class RunnableSerializable {
        <<abstract>>
        +to_json() str
        +save() void
    }

    class RunnableSequence~Input,Output~ {
        -first: Runnable
        -middle: List~Runnable~
        -last: Runnable
        +invoke(input, config) Output
        +get_graph() Graph
    }

    class RunnableParallel~Input,Output~ {
        -steps: Dict~str,Runnable~
        +invoke(input, config) Output
    }

    class RunnableLambda~Input,Output~ {
        -func: Callable
        +invoke(input, config) Output
    }

    class RunnableBinding~Input,Output~ {
        -bound: Runnable
        -kwargs: Dict
        +invoke(input, config) Output
    }

    class RunnableWithFallbacks~Input,Output~ {
        -runnable: Runnable
        -fallbacks: List~Runnable~
        +invoke(input, config) Output
    }

    class RunnableRetry~Input,Output~ {
        -bound: Runnable
        -kwargs: RetryConfig
        +invoke(input, config) Output
    }

    class BaseChatModel {
        +invoke(messages, config) AIMessage
        +_generate(messages) ChatResult
    }

    class BasePromptTemplate {
        +invoke(input, config) PromptValue
        +format(input) str
    }

    class BaseOutputParser {
        +invoke(text, config) ParsedOutput
        +parse(text) ParsedOutput
    }

    Runnable <|-- RunnableSerializable
    RunnableSerializable <|-- RunnableSequence
    RunnableSerializable <|-- RunnableParallel
    RunnableSerializable <|-- RunnableLambda
    RunnableSerializable <|-- RunnableBinding
    RunnableSerializable <|-- RunnableWithFallbacks
    RunnableSerializable <|-- RunnableRetry
    RunnableSerializable <|-- BaseChatModel
    RunnableSerializable <|-- BasePromptTemplate
    RunnableSerializable <|-- BaseOutputParser
```

### Runnable 组合原语

#### 1. RunnableSequence（顺序执行）

**源码位置**: `libs/core/langchain_core/runnables/base.py:3400-3800`

```python
class RunnableSequence(RunnableSerializable[Input, Output]):
    """一个 Runnable 序列，按顺序调用

    RunnableSequence 将一系列 Runnable 链接在一起，其中一个的输出
    作为下一个的输入。

    示例:
        .. code-block:: python

            from langchain_core.runnables import RunnableLambda

            sequence = RunnableLambda(lambda x: x + 1) | RunnableLambda(lambda x: x * 2)
            sequence.invoke(1)  # 输出: 4
            sequence.batch([1, 2, 3])  # 输出: [4, 6, 8]
    """

    first: Runnable[Input, Any]
    """序列中的第一个 Runnable"""

    middle: list[Runnable[Any, Any]] = Field(default_factory=list)
    """中间的 Runnable 列表"""

    last: Runnable[Any, Output]
    """序列中的最后一个 Runnable"""

    def __or__(
        self,
        other: Union[
            Runnable[Any, Other],
            Callable[[Any], Other],
            Mapping[str, Union[Runnable[Any, Other], Callable[[Any], Other], Any]],
        ],
    ) -> RunnableSequence[Input, Other]:
        """重写 | 操作符以优化链的构建

        避免创建嵌套的 RunnableSequence，而是展平为单个序列
        """
        if isinstance(other, RunnableSequence):
            return RunnableSequence(
                first=self.first,
                middle=[*self.middle, self.last, other.first, *other.middle],
                last=other.last,
            )
        else:
            return RunnableSequence(
                first=self.first,
                middle=[*self.middle, self.last],
                last=coerce_to_runnable(other),
            )

    def invoke(self, input: Input, config: Optional[RunnableConfig] = None) -> Output:
        """顺序调用序列中的每个 Runnable"""
        config = ensure_config(config)
        callback_manager = get_callback_manager_for_config(config)

        # 在回调中记录链的开始
        run_manager = callback_manager.on_chain_start(
            dumpd(self),
            input,
            name=config.get("run_name"),
        )

        # 执行第一个 Runnable
        try:
            for step in [self.first, *self.middle, self.last]:
                input = step.invoke(
                    input,
                    patch_config(config, callbacks=run_manager.get_child()),
                )
        except BaseException as e:
            run_manager.on_chain_error(e)
            raise
        else:
            run_manager.on_chain_end(input)
            return cast(Output, input)

    async def ainvoke(
        self, input: Input, config: Optional[RunnableConfig] = None
    ) -> Output:
        """异步顺序调用"""
        # 异步版本实现...
        ...
```

**执行流程图**：

```mermaid
sequenceDiagram
    participant User
    participant Sequence as RunnableSequence
    participant First as first
    participant Middle as middle[0..n]
    participant Last as last
    participant CallbackManager

    User->>Sequence: invoke(input)
    Sequence->>CallbackManager: on_chain_start()
    Sequence->>First: invoke(input)
    First-->>Sequence: output1

    loop For each in middle
        Sequence->>Middle: invoke(output_i)
        Middle-->>Sequence: output_i+1
    end

    Sequence->>Last: invoke(output_n)
    Last-->>Sequence: final_output
    Sequence->>CallbackManager: on_chain_end()
    Sequence-->>User: final_output
```

#### 2. RunnableParallel（并行执行）

**源码位置**: `libs/core/langchain_core/runnables/base.py:4200-4600`

```python
class RunnableParallel(RunnableSerializable[Input, dict[str, Any]]):
    """并行运行一组 Runnable 的字典

    RunnableParallel 并发调用 Runnable，为每个提供相同的输入。
    结果以字典形式返回。

    示例:
        .. code-block:: python

            from langchain_core.runnables import RunnableLambda

            parallel = RunnableParallel(
                add=RunnableLambda(lambda x: x + 1),
                mul=RunnableLambda(lambda x: x * 2),
            )
            parallel.invoke(3)  # 输出: {"add": 4, "mul": 6}
    """

    steps: Mapping[str, Runnable[Input, Any]]
    """要并行运行的步骤字典"""

    def invoke(
        self, input: Input, config: Optional[RunnableConfig] = None
    ) -> dict[str, Any]:
        """并行调用所有步骤"""
        config = ensure_config(config)

        # 使用线程池并行执行
        with get_executor_for_config(config) as executor:
            futures = {
                key: executor.submit(
                    runnable.invoke,
                    input,
                    patch_config(config, callbacks=run_manager.get_child(tag=key)),
                )
                for key, runnable in self.steps.items()
            }

            # 收集结果
            output = {key: future.result() for key, future in futures.items()}

        return output

    async def ainvoke(
        self, input: Input, config: Optional[RunnableConfig] = None
    ) -> dict[str, Any]:
        """异步并行调用（使用 asyncio.gather）"""
        # 创建所有异步任务
        coros = {
            key: runnable.ainvoke(
                input,
                patch_config(config, callbacks=run_manager.get_child(tag=key)),
            )
            for key, runnable in self.steps.items()
        }

        # 并发执行
        results = await asyncio.gather(*coros.values())

        return dict(zip(coros.keys(), results))
```

**执行流程图**：

```mermaid
sequenceDiagram
    participant User
    participant Parallel as RunnableParallel
    participant Thread1 as step1 (线程1)
    participant Thread2 as step2 (线程2)
    participant Thread3 as step3 (线程3)

    User->>Parallel: invoke(input)

    par 并行执行
        Parallel->>Thread1: invoke(input)
        Parallel->>Thread2: invoke(input)
        Parallel->>Thread3: invoke(input)
    end

    Thread1-->>Parallel: output1
    Thread2-->>Parallel: output2
    Thread3-->>Parallel: output3

    Parallel->>Parallel: 合并结果为字典
    Parallel-->>User: {"step1": output1, "step2": output2, "step3": output3}
```

### Runnable 装饰器模式

#### 1. RunnableWithFallbacks（故障转移）

```python
# 用法示例
primary_model = ChatOpenAI(model="gpt-4")
fallback_model = ChatAnthropic(model="claude-3")

chain = primary_model.with_fallbacks([fallback_model])

# 如果 GPT-4 失败，自动切换到 Claude
response = chain.invoke("Hello!")
```

#### 2. RunnableRetry（重试）

```python
# 用法示例
chain = ChatOpenAI(model="gpt-4").with_retry(
    retry_if_exception_type=(RateLimitError,),
    wait_exponential_jitter=True,
    stop_after_attempt=3,
)

# 自动重试最多3次（指数退避）
response = chain.invoke("Hello!")
```

#### 3. RunnableBinding（参数绑定）

```python
# 用法示例
base_llm = ChatOpenAI()

# 绑定特定参数
creative_llm = base_llm.bind(temperature=0.9, max_tokens=500)
precise_llm = base_llm.bind(temperature=0.1)

creative_response = creative_llm.invoke("Write a poem")
precise_response = precise_llm.invoke("What is 2+2?")
```

---

## 分层架构详解

### 第1层：基础设施层 (Infrastructure Layer)

**职责**: 提供核心基础设施能力，支撑上层功能。

#### 1.1 回调系统 (Callbacks)

**源码位置**: `libs/core/langchain_core/callbacks/`

**核心类**:
- `BaseCallbackHandler`: 回调处理器基类
- `CallbackManager`: 回调管理器
- `AsyncCallbackManager`: 异步回调管理器

**回调生命周期**:

```mermaid
stateDiagram-v2
    [*] --> on_chain_start: 链开始
    on_chain_start --> on_llm_start: LLM调用开始
    on_llm_start --> on_llm_new_token: 流式token生成
    on_llm_new_token --> on_llm_new_token: 继续生成
    on_llm_new_token --> on_llm_end: LLM调用结束
    on_llm_end --> on_chain_end: 链结束
    on_chain_end --> [*]

    on_llm_start --> on_llm_error: 发生错误
    on_llm_error --> on_chain_error: 链错误
    on_chain_error --> [*]
```

**回调接口**:

```python
class BaseCallbackHandler:
    """回调处理器基类"""

    def on_llm_start(
        self,
        serialized: Dict[str, Any],
        prompts: List[str],
        **kwargs: Any,
    ) -> Any:
        """LLM 开始运行时调用"""

    def on_chat_model_start(
        self,
        serialized: Dict[str, Any],
        messages: List[List[BaseMessage]],
        **kwargs: Any,
    ) -> Any:
        """聊天模型开始运行时调用"""

    def on_llm_new_token(
        self,
        token: str,
        **kwargs: Any,
    ) -> Any:
        """生成新 token 时调用（流式）"""

    def on_llm_end(
        self,
        response: LLMResult,
        **kwargs: Any,
    ) -> Any:
        """LLM 结束运行时调用"""

    def on_llm_error(
        self,
        error: Union[Exception, KeyboardInterrupt],
        **kwargs: Any,
    ) -> Any:
        """LLM 遇到错误时调用"""

    def on_chain_start(
        self,
        serialized: Dict[str, Any],
        inputs: Dict[str, Any],
        **kwargs: Any,
    ) -> Any:
        """链开始运行时调用"""

    def on_chain_end(
        self,
        outputs: Dict[str, Any],
        **kwargs: Any,
    ) -> Any:
        """链结束运行时调用"""

    def on_chain_error(
        self,
        error: Union[Exception, KeyboardInterrupt],
        **kwargs: Any,
    ) -> Any:
        """链遇到错误时调用"""

    def on_tool_start(
        self,
        serialized: Dict[str, Any],
        input_str: str,
        **kwargs: Any,
    ) -> Any:
        """工具开始运行时调用"""

    def on_tool_end(
        self,
        output: str,
        **kwargs: Any,
    ) -> Any:
        """工具结束运行时调用"""

    def on_tool_error(
        self,
        error: Union[Exception, KeyboardInterrupt],
        **kwargs: Any,
    ) -> Any:
        """工具遇到错误时调用"""

    def on_agent_action(
        self,
        action: AgentAction,
        **kwargs: Any,
    ) -> Any:
        """Agent 采取行动时调用"""

    def on_agent_finish(
        self,
        finish: AgentFinish,
        **kwargs: Any,
    ) -> Any:
        """Agent 完成时调用"""
```

#### 1.2 跟踪系统 (Tracers)

**源码位置**: `libs/core/langchain_core/tracers/`

**核心组件**:
- `LangChainTracer`: 与 LangSmith 集成的跟踪器
- `StdOutCallbackHandler`: 标准输出跟踪器
- `_StreamingCallbackHandler`: 流式回调处理器

**跟踪数据流**:

```mermaid
graph LR
    A[Runnable执行] --> B[Tracer记录]
    B --> C[本地日志]
    B --> D[LangSmith]
    B --> E[自定义后端]

    D --> F[Web UI]
    D --> G[分析工具]
    D --> H[调试器]
```

#### 1.3 缓存系统 (Cache)

**源码位置**: `libs/core/langchain_core/caches.py`

**缓存层次**:

```python
class BaseCache(ABC):
    """缓存基类"""

    @abstractmethod
    def lookup(self, prompt: str, llm_string: str) -> Optional[List[Generation]]:
        """查找缓存"""

    @abstractmethod
    def update(self, prompt: str, llm_string: str, return_val: List[Generation]) -> None:
        """更新缓存"""
```

**缓存实现**:
- `InMemoryCache`: 内存缓存（进程内）
- `SQLiteCache`: SQLite 持久化缓存
- `RedisCache`: Redis 分布式缓存
- 自定义缓存（通过继承 `BaseCache`）

#### 1.4 速率限制器 (Rate Limiters)

**源码位置**: `libs/core/langchain_core/rate_limiters.py`

```python
class BaseRateLimiter(ABC):
    """速率限制器基类"""

    @abstractmethod
    async def acquire(self, *, blocking: bool = True) -> bool:
        """获取令牌"""

    @abstractmethod
    async def aacquire(self, *, blocking: bool = True) -> bool:
        """异步获取令牌"""
```

### 第2层：核心抽象层 (Core Abstractions)

#### 2.1 语言模型抽象

**继承层次**:

```mermaid
classDiagram
    class BaseLanguageModel {
        <<abstract>>
        +generate_prompt() LLMResult
        +agenerate_prompt() LLMResult
        +predict() str
        +apredict() str
    }

    class BaseLLM {
        <<abstract>>
        +_generate() LLMResult
        +_agenerate() LLMResult
        +invoke() str
    }

    class BaseChatModel {
        <<abstract>>
        +_generate() ChatResult
        +_agenerate() ChatResult
        +invoke() AIMessage
        +bind_tools() BaseChatModel
    }

    class SimpleChatModel {
        <<abstract>>
        +_call() str
    }

    BaseLanguageModel <|-- BaseLLM
    BaseLanguageModel <|-- BaseChatModel
    BaseChatModel <|-- SimpleChatModel
```

**BaseChatModel 核心方法**:

```python
class BaseChatModel(BaseLanguageModel[LanguageModelInput, AIMessage]):
    """聊天模型基类

    文件: libs/core/langchain_core/language_models/chat_models.py
    行数: ~2000+ 行
    """

    @abstractmethod
    def _generate(
        self,
        messages: List[BaseMessage],
        stop: Optional[List[str]] = None,
        run_manager: Optional[CallbackManagerForLLMRun] = None,
        **kwargs: Any,
    ) -> ChatResult:
        """生成聊天完成（子类必须实现）"""

    async def _agenerate(
        self,
        messages: List[BaseMessage],
        stop: Optional[List[str]] = None,
        run_manager: Optional[AsyncCallbackManagerForLLMRun] = None,
        **kwargs: Any,
    ) -> ChatResult:
        """异步生成（可选重写以实现原生异步）"""
        return await run_in_executor(
            None,
            self._generate,
            messages,
            stop,
            run_manager.get_sync() if run_manager else None,
            **kwargs,
        )

    def invoke(
        self,
        input: LanguageModelInput,
        config: Optional[RunnableConfig] = None,
        **kwargs: Any,
    ) -> AIMessage:
        """调用聊天模型（实现 Runnable 接口）"""
        config = ensure_config(config)

        # 标准化输入
        messages = convert_to_messages(input)

        # 处理缓存
        llm_cache = get_llm_cache()
        if llm_cache:
            cached = llm_cache.lookup(messages, self._get_llm_string())
            if cached:
                return cached[0].message

        # 获取回调管理器
        callback_manager = get_callback_manager_for_config(config)
        run_manager = callback_manager.on_chat_model_start(
            self.dict(),
            [messages],
            name=config.get("run_name"),
        )[0]

        # 生成
        try:
            result = self._generate(
                messages,
                stop=config.get("stop"),
                run_manager=run_manager,
                **kwargs,
            )
        except BaseException as e:
            run_manager.on_llm_error(e)
            raise
        else:
            run_manager.on_llm_end(result)

            # 更新缓存
            if llm_cache:
                llm_cache.update(messages, self._get_llm_string(), result.generations)

            return result.generations[0].message

    def bind_tools(
        self,
        tools: Sequence[Union[Dict[str, Any], Type[BaseModel], Callable, BaseTool]],
        **kwargs: Any,
    ) -> Runnable[LanguageModelInput, AIMessage]:
        """绑定工具到模型（启用函数调用）"""
        formatted_tools = [convert_to_openai_tool(tool) for tool in tools]
        return self.bind(tools=formatted_tools, **kwargs)

    # ... 还有更多方法
```

#### 2.2 消息系统 (Messages)

**消息类型层次**:

```mermaid
classDiagram
    class BaseMessage {
        +content: str | List
        +additional_kwargs: dict
        +response_metadata: dict
        +type: str
    }

    class HumanMessage {
        +type = "human"
    }

    class AIMessage {
        +type = "ai"
        +tool_calls: List[ToolCall]
    }

    class SystemMessage {
        +type = "system"
    }

    class FunctionMessage {
        +type = "function"
        +name: str
    }

    class ToolMessage {
        +type = "tool"
        +tool_call_id: str
    }

    BaseMessage <|-- HumanMessage
    BaseMessage <|-- AIMessage
    BaseMessage <|-- SystemMessage
    BaseMessage <|-- FunctionMessage
    BaseMessage <|-- ToolMessage
```

**Block Translators（消息格式转换）**:

不同的 LLM 提供商有不同的消息格式。LangChain 通过 Block Translators 进行格式转换。

**源码位置**: `libs/core/langchain_core/messages/block_translators/`

```
block_translators/
├── openai.py          # OpenAI 格式转换
├── anthropic.py       # Anthropic (Claude) 格式转换
├── groq.py            # Groq 格式转换
├── google_genai.py    # Google Gemini 格式转换
├── google_vertexai.py # Google Vertex AI 格式转换
├── bedrock.py         # AWS Bedrock 格式转换
└── langchain_v0.py    # LangChain v0 兼容性转换
```

**转换流程**:

```mermaid
graph LR
    A[LangChain Messages] --> B{Block Translator}
    B --> C[OpenAI Format]
    B --> D[Anthropic Format]
    B --> E[Groq Format]
    B --> F[Google Format]

    C --> G[OpenAI API]
    D --> H[Anthropic API]
    E --> I[Groq API]
    F --> J[Google API]
```

### 第3层：高级抽象层

#### 3.1 Agents (代理系统)

**源码位置**: `libs/langchain/langchain_classic/agents/`
**子模块数**: 19 个

**Agent 架构**:

```mermaid
graph TB
    subgraph "Agent Executor"
        AE[AgentExecutor]
    end

    subgraph "Agent"
        AG[Agent]
        PR[Prompt]
        LLM[LLM]
        OP[OutputParser]
    end

    subgraph "Tools"
        T1[Tool 1]
        T2[Tool 2]
        T3[Tool 3]
    end

    subgraph "Memory"
        MEM[ConversationMemory]
    end

    AE --> AG
    AE --> MEM
    AE --> T1
    AE --> T2
    AE --> T3

    AG --> PR
    AG --> LLM
    AG --> OP

    style AE fill:#ff6b6b
    style AG fill:#4ecdc4
```

**Agent 执行循环**:

```mermaid
stateDiagram-v2
    [*] --> Planning: 用户输入
    Planning --> ToolSelection: LLM决策
    ToolSelection --> ToolExecution: 选择工具
    ToolExecution --> ObservationAnalysis: 工具执行
    ObservationAnalysis --> Planning: 需要更多信息
    ObservationAnalysis --> FinalAnswer: 完成任务
    FinalAnswer --> [*]
```

**Agent 类型**:

1. **Zero-shot ReAct**: 根据工具描述决定使用哪个工具
2. **Structured Tool Chat**: 支持多参数工具
3. **OpenAI Functions**: 利用 OpenAI 的函数调用 API
4. **Conversational**: 对话式 Agent
5. **Self-ask with Search**: 自问自答型Agent
6. **ReAct Docstore**: 结合文档存储的 ReAct

#### 3.2 Chains (链式调用)

**源码位置**: `libs/langchain/langchain_classic/chains/`
**子模块数**: 30 个

**Chain 类型**:

```mermaid
mindmap
  root((Chains))
    Sequential
      SimpleSequentialChain
      SequentialChain
      TransformChain
    Router
      MultiPromptChain
      MultiRetrievalQAChain
      LLMRouterChain
    Combine Docs
      StuffDocumentsChain
      MapReduceDocumentsChain
      RefineDocumentsChain
      MapRerankDocumentsChain
    QA
      ConversationalRetrievalChain
      RetrievalQA
      VectorDBQA
    Specialized
      SQLDatabaseChain
      APIChain
      GraphQAChain
```

---

## 核心设计模式

### 1. 策略模式 (Strategy Pattern)

**应用场景**: 不同的语言模型、嵌入模型、向量存储

```python
# 策略接口
class BaseChatModel:
    def _generate(self, messages): ...

# 具体策略
class ChatOpenAI(BaseChatModel): ...
class ChatAnthropic(BaseChatModel): ...
class ChatGroq(BaseChatModel): ...

# 使用
def process_with_model(model: BaseChatModel, input: str):
    return model.invoke(input)

# 可以随意切换策略
process_with_model(ChatOpenAI(), "Hello")
process_with_model(ChatAnthropic(), "Hello")
```

### 2. 装饰器模式 (Decorator Pattern)

**应用场景**: 为 Runnable 添加额外功能

```python
# 基础组件
llm = ChatOpenAI()

# 添加重试装饰
llm_with_retry = llm.with_retry(max_attempts=3)

# 添加故障转移装饰
llm_with_fallback = llm.with_fallbacks([ChatAnthropic()])

# 添加配置装饰
llm_with_config = llm.with_config({"temperature": 0.9})

# 可以层层装饰
final_llm = (
    llm
    .with_retry(max_attempts=3)
    .with_fallbacks([ChatAnthropic()])
    .with_config({"temperature": 0.9})
)
```

### 3. 建造者模式 (Builder Pattern)

**应用场景**: 构建复杂的 Agent

```python
# 使用建造者模式创建 Agent
agent = (
    create_tool_calling_agent()
    .with_llm(ChatOpenAI(model="gpt-4"))
    .with_tools([search_tool, calculator_tool])
    .with_prompt(custom_prompt)
    .with_memory(ConversationBufferMemory())
    .build()
)
```

### 4. 观察者模式 (Observer Pattern)

**应用场景**: 回调系统

```python
class CustomHandler(BaseCallbackHandler):
    def on_llm_start(self, serialized, prompts, **kwargs):
        print(f"Starting LLM with prompts: {prompts}")

    def on_llm_end(self, response, **kwargs):
        print(f"LLM finished with: {response}")

# 注册观察者
chain = llm | output_parser
chain.invoke("Hello", config={"callbacks": [CustomHandler()]})
```

### 5. 工厂模式 (Factory Pattern)

**应用场景**: 创建不同类型的组件

```python
def create_chat_model(provider: str, **kwargs):
    """工厂函数：根据提供商创建聊天模型"""
    factories = {
        "openai": ChatOpenAI,
        "anthropic": ChatAnthropic,
        "groq": ChatGroq,
        "ollama": ChatOllama,
    }

    if provider not in factories:
        raise ValueError(f"Unknown provider: {provider}")

    return factories[provider](**kwargs)

# 使用
model = create_chat_model("openai", model="gpt-4", temperature=0.7)
```

---

## 数据流与控制流

### 典型 RAG 应用的数据流

```mermaid
sequenceDiagram
    participant User
    participant Chain
    participant Retriever
    participant VectorStore
    participant LLM
    participant CallbackManager

    User->>Chain: invoke("问题")
    Chain->>CallbackManager: on_chain_start()

    Chain->>Retriever: get_relevant_documents("问题")
    Retriever->>VectorStore: similarity_search("问题")
    VectorStore-->>Retriever: [Doc1, Doc2, Doc3]
    Retriever-->>Chain: [Doc1, Doc2, Doc3]

    Chain->>Chain: 格式化prompt(问题 + 文档)
    Chain->>LLM: invoke(formatted_prompt)

    LLM->>CallbackManager: on_llm_start()

    loop 流式生成
        LLM->>CallbackManager: on_llm_new_token(token)
        LLM->>Chain: yield token
        Chain->>User: yield token
    end

    LLM->>CallbackManager: on_llm_end()
    Chain->>CallbackManager: on_chain_end()

    LLM-->>Chain: 完整响应
    Chain-->>User: 完整响应
```

---

## 性能优化设计

### 1. 批处理优化

```python
# 默认实现：使用线程池并行
class Runnable:
    def batch(self, inputs: List[Input]) -> List[Output]:
        with ThreadPoolExecutor() as executor:
            return list(executor.map(self.invoke, inputs))

# 优化实现：使用原生批处理API
class ChatOpenAI:
    def batch(self, inputs: List[Input]) -> List[Output]:
        # 使用 OpenAI 的批处理 API
        return self._client.create_batch(inputs)
```

### 2. 流式输出优化

```python
# 支持服务器端事件流 (SSE)
async def astream_events(self, input):
    """流式输出事件

    优化：
    1. 使用生成器避免内存溢出
    2. 增量输出提升响应速度
    3. 支持中断和取消
    """
    async for chunk in self._astream(input):
        yield {"event": "chunk", "data": chunk}
    yield {"event": "end"}
```

### 3. 缓存策略

```python
# 多层缓存
class LLMWithCache:
    def __init__(self):
        self.l1_cache = InMemoryCache()  # 快速本地缓存
        self.l2_cache = RedisCache()     # 分布式缓存

    def invoke(self, input):
        # L1 查找
        if result := self.l1_cache.lookup(input):
            return result

        # L2 查找
        if result := self.l2_cache.lookup(input):
            self.l1_cache.update(input, result)
            return result

        # 实际调用
        result = self._actual_invoke(input)

        # 更新缓存
        self.l1_cache.update(input, result)
        self.l2_cache.update(input, result)

        return result
```

---

## 总结

LangChain 的架构设计体现了以下核心优势：

1. **高度模块化**: Monorepo + 接口驱动
2. **强大的组合能力**: Runnable 系统 + LCEL
3. **可观测性**: 完善的回调和跟踪系统
4. **可扩展性**: 插件化的集成机制
5. **生产就绪**: 缓存、重试、故障转移等企业级功能

这种架构使得 LangChain 能够：
- 快速适应新的 LLM 提供商
- 支持复杂的应用场景
- 保持代码的可维护性
- 提供优秀的开发者体验

---

**下一步**: 查看 `CODE_ANALYSIS.md` 了解核心代码的逐行解析。

---

© 2025 LangChain 代码仓库分析项目
