# LangChain 开发者指南

> **文档版本**: 1.0.0
> **最后更新**: 2025-11-15
> **适用对象**: LangChain 贡献者、扩展开发者、高级用户

---

## 📑 目录

1. [开发环境设置](#开发环境设置)
2. [代码规范与最佳实践](#代码规范与最佳实践)
3. [测试指南](#测试指南)
4. [贡献工作流](#贡献工作流)
5. [扩展开发指南](#扩展开发指南)
6. [调试技巧](#调试技巧)
7. [常见问题](#常见问题)

---

## 开发环境设置

### 前置要求

| 工具 | 最低版本 | 推荐版本 | 用途 |
|------|----------|----------|------|
| **Python** | 3.10.0 | 3.12.0 | 主要编程语言 |
| **uv** | 最新 | 最新 | 快速包管理器 |
| **Git** | 2.20+ | 最新 | 版本控制 |
| **Make** | - | - | 构建工具（可选）|

### 步骤 1: 克隆仓库

```bash
# 克隆主仓库
git clone https://github.com/langchain-ai/langchain.git
cd langchain

# 如果你要贡献代码，先 fork 仓库，然后克隆你的 fork
git clone https://github.com/YOUR_USERNAME/langchain.git
cd langchain

# 添加上游仓库
git remote add upstream https://github.com/langchain-ai/langchain.git
```

### 步骤 2: 安装 uv（推荐）

`uv` 是一个极快的 Python 包管理器，LangChain 项目推荐使用。

```bash
# macOS/Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"

# 或使用 pip
pip install uv
```

**为什么使用 uv？**
- ⚡ **快速**: 比 pip 快 10-100 倍
- 🔒 **可靠**: 确定性的依赖解析
- 📦 **兼容**: 完全兼容 pip
- 🎯 **简单**: 单一工具管理所有依赖

### 步骤 3: 安装开发依赖

#### 安装 langchain-core（核心库）

```bash
cd libs/core

# 安装包及其开发依赖
uv sync --all-extras

# 或者使用 pip（传统方式）
pip install -e ".[dev,test,lint,typing]"

cd ../..
```

#### 安装 langchain-classic（主包）

```bash
cd libs/langchain

# 安装包及其开发依赖
uv sync --all-extras

# 或者使用 pip
pip install -e ".[dev,test,lint,typing]"

cd ../..
```

#### 安装特定合作伙伴包

```bash
# 例如安装 OpenAI 集成
cd libs/partners/openai
uv sync --all-extras
cd ../../..

# 例如安装 Anthropic 集成
cd libs/partners/anthropic
uv sync --all-extras
cd ../../..
```

### 步骤 4: 验证安装

```bash
# 检查 Python 版本
python --version  # 应该 >= 3.10

# 进入 Python REPL 测试导入
python -c "import langchain_core; print(langchain_core.__version__)"
python -c "import langchain_classic; print(langchain_classic.__version__)"

# 运行简单测试
cd libs/core
pytest tests/unit_tests/test_imports.py
```

### 步骤 5: 配置 IDE

#### VSCode 配置

项目已包含 `.vscode/` 配置，建议的扩展：

```json
{
  "recommendations": [
    "ms-python.python",
    "ms-python.vscode-pylance",
    "charliermarsh.ruff",
    "ms-python.mypy-type-checker",
    "tamasfe.even-better-toml"
  ]
}
```

**设置 Python 解释器**：

1. 按 `Cmd/Ctrl + Shift + P`
2. 选择 "Python: Select Interpreter"
3. 选择项目虚拟环境中的 Python

#### PyCharm 配置

1. **打开项目**: File → Open → 选择 `langchain` 目录
2. **配置解释器**: Settings → Project → Python Interpreter → 选择虚拟环境
3. **启用 Ruff**: Settings → Tools → External Tools → 添加 Ruff
4. **启用 MyPy**: Settings → Tools → External Tools → 添加 MyPy

---

## 代码规范与最佳实践

LangChain 遵循严格的代码规范，确保代码质量和一致性。

### CLAUDE.md 开发规范

**位置**: `/home/user/langchain/CLAUDE.md`（8,937 字节）

这是项目的核心开发规范文档，所有贡献者必须遵守。

#### 核心原则（摘自 CLAUDE.md）

##### 1. ⚠️ **保持稳定的公共接口**（关键！）

```python
# ❌ 错误 - 破坏性更改
def get_user(id, verbose=False):  # 更改了参数名
    pass

# ✅ 正确 - 保持稳定
def get_user(user_id: str, verbose: bool = False) -> User:
    """Retrieve user by ID with optional verbose output."""
    pass
```

**规则**:
- ✅ 导出的函数/类必须保持签名稳定
- ✅ 新参数必须是可选的，使用 `*, new_param: str = "default"`
- ✅ 重大更改必须标记为 `@beta` 或 `@deprecated`
- ❌ 不要更改现有参数的位置或名称

##### 2. 代码质量标准

**所有 Python 代码必须包含类型提示和返回类型**

```python
# ❌ 错误
def p(u, d):
    return [x for x in u if x not in d]

# ✅ 正确
def filter_unknown_users(users: list[str], known_users: set[str]) -> list[str]:
    """Filter out users that are not in the known users set.

    Args:
        users: List of user identifiers to filter.
        known_users: Set of known/valid user identifiers.

    Returns:
        List of users that are not in the known_users set.
    """
    return [user for user in users if user not in known_users]
```

**风格要求**:
- ✅ 使用描述性、自解释的变量名
- ✅ 函数超过 20 行时考虑拆分
- ✅ 避免过度抽象或过早优化
- ✅ 遵循项目现有模式

##### 3. 测试要求

**每个新功能或 Bug 修复必须有单元测试**

```python
def test_filter_unknown_users():
    """Test filtering unknown users from a list."""
    users = ["alice", "bob", "charlie"]
    known_users = {"alice", "bob"}

    result = filter_unknown_users(users, known_users)

    assert result == ["charlie"]
    assert len(result) == 1
```

**测试组织**:
- 📁 `tests/unit_tests/` - 单元测试（不允许网络调用）
- 📁 `tests/integration_tests/` - 集成测试（允许网络调用）
- 🧪 使用 `pytest` 框架

**测试质量检查清单**:
- [ ] 测试失败时能检测到你的新逻辑被破坏
- [ ] 覆盖了正常路径（happy path）
- [ ] 覆盖了边界情况和错误条件
- [ ] 使用 fixtures/mocks 处理外部依赖
- [ ] 测试是确定性的（无闪烁测试）

##### 4. 安全检查清单

- ❌ 不使用 `eval()`, `exec()`, 或 `pickle` 处理用户输入
- ✅ 适当的异常处理（不使用裸 `except:`）
- ✅ 使用 `msg` 变量处理错误消息
- ✅ 删除不可达/注释的代码
- ✅ 确保资源正确清理（文件句柄、连接）

```python
# ❌ 错误
def load_config(path):
    with open(path) as f:
        return eval(f.read())  # ⚠️ 永远不要 eval 配置

# ✅ 正确
import json

def load_config(path: str) -> dict:
    with open(path) as f:
        return json.load(f)
```

##### 5. 文档标准

**使用 Google 风格的 docstring**

```python
def send_email(to: str, msg: str, *, priority: str = "normal") -> bool:
    """
    Send an email to a recipient with specified priority.

    Args:
        to: The email address of the recipient.
        msg: The message body to send.
        priority: Email priority level (`'low'`, `'normal'`, `'high'`).

    Returns:
        `True` if email was sent successfully, `False` otherwise.

    Raises:
        `InvalidEmailError`: If the email address format is invalid.
        `SMTPConnectionError`: If unable to connect to email server.
    """
    pass
```

**文档指南**:
- ✅ 类型在函数签名中，不在 docstring 中
- ✅ 如果有默认值，除非有后处理或条件设置，否则不要在 docstring 中重复
- ✅ 关注"为什么"而非"什么"
- ✅ 文档所有参数、返回值和异常
- ✅ 简洁但清晰
- ✅ 使用美式英语拼写（例如 "behavior"，而非 "behaviour"）

### Ruff 配置

**文件**: `pyproject.toml`

```toml
[tool.ruff.lint]
select = ["ALL"]  # 启用所有规则
ignore = [
    "C90",     # McCabe 复杂度
    "COM812",  # 与 formatter 冲突
    "FIX002",  # 允许 TODO 注释
    "PLR09",   # 允许多参数/语句
    "RUF012",  # 与 Pydantic 兼容
    "TC001-003", # 与 Pydantic 兼容
]

[tool.ruff.lint.pydocstyle]
convention = "google"  # Google 风格 docstring
```

**运行 Ruff**:

```bash
# 检查代码
ruff check .

# 自动修复
ruff check . --fix

# 格式化代码
ruff format .
```

### MyPy 类型检查

```bash
# 运行类型检查
mypy .

# 特定文件
mypy path/to/file.py
```

---

## 测试指南

### 运行测试

#### 单元测试

```bash
# langchain-core 单元测试
cd libs/core
pytest tests/unit_tests/

# langchain-classic 单元测试
cd libs/langchain
pytest tests/unit_tests/

# 运行特定测试文件
pytest tests/unit_tests/test_runnables.py

# 运行特定测试函数
pytest tests/unit_tests/test_runnables.py::test_runnable_sequence

# 显示详细输出
pytest tests/unit_tests/ -v

# 显示打印语句
pytest tests/unit_tests/ -s

# 并行运行测试（更快）
pytest tests/unit_tests/ -n auto
```

#### 集成测试

```bash
# ⚠️ 注意：集成测试需要 API 密钥
cd libs/langchain
pytest tests/integration_tests/

# 设置 API 密钥（示例）
export OPENAI_API_KEY="sk-..."
export ANTHROPIC_API_KEY="sk-ant-..."
```

#### 测试覆盖率

```bash
# 生成覆盖率报告
pytest tests/unit_tests/ --cov=langchain_core --cov-report=html

# 查看报告
open htmlcov/index.html  # macOS
xdg-open htmlcov/index.html  # Linux
```

### 编写测试

#### 基本测试结构

```python
# tests/unit_tests/test_example.py
import pytest
from langchain_core.runnables import RunnableLambda


def test_runnable_lambda_invoke():
    """Test that RunnableLambda can invoke a simple function."""
    # Arrange: 设置测试数据
    add_one = RunnableLambda(lambda x: x + 1)
    input_value = 5

    # Act: 执行操作
    result = add_one.invoke(input_value)

    # Assert: 验证结果
    assert result == 6
    assert isinstance(result, int)


def test_runnable_lambda_batch():
    """Test that RunnableLambda can batch process inputs."""
    add_one = RunnableLambda(lambda x: x + 1)
    inputs = [1, 2, 3, 4, 5]

    results = add_one.batch(inputs)

    assert results == [2, 3, 4, 5, 6]
    assert len(results) == len(inputs)
```

#### 使用 Fixtures

```python
import pytest
from langchain_core.embeddings import FakeEmbeddings
from langchain_core.vectorstores import InMemoryVectorStore


@pytest.fixture
def embeddings():
    """Provide fake embeddings for testing."""
    return FakeEmbeddings(size=384)


@pytest.fixture
def vectorstore(embeddings):
    """Provide an in-memory vector store for testing."""
    return InMemoryVectorStore(embeddings)


def test_vectorstore_add_documents(vectorstore):
    """Test adding documents to vector store."""
    from langchain_core.documents import Document

    docs = [
        Document(page_content="Document 1"),
        Document(page_content="Document 2"),
    ]

    vectorstore.add_documents(docs)

    results = vectorstore.similarity_search("Document", k=2)
    assert len(results) == 2
```

#### 异步测试

```python
import pytest


@pytest.mark.asyncio
async def test_async_runnable():
    """Test async invocation."""
    from langchain_core.runnables import RunnableLambda

    async def async_add_one(x: int) -> int:
        return x + 1

    runnable = RunnableLambda(async_add_one)

    result = await runnable.ainvoke(5)
    assert result == 6
```

#### Mock 外部依赖

```python
from unittest.mock import Mock, patch
import pytest


def test_chat_model_with_mock():
    """Test chat model with mocked API."""
    from langchain_core.language_models.chat_models import BaseChatModel
    from langchain_core.messages import AIMessage, HumanMessage

    with patch("openai.ChatCompletion.create") as mock_create:
        # 配置 mock
        mock_create.return_value = {
            "choices": [{"message": {"content": "Mocked response"}}]
        }

        # 测试代码
        # ... 你的测试逻辑
```

---

## 贡献工作流

### 1. 创建 Feature Branch

```bash
# 确保在最新的 main 分支
git checkout main
git pull upstream main

# 创建新分支
git checkout -b feat/my-new-feature

# 或者修复 bug
git checkout -b fix/issue-12345
```

### 2. 进行更改

```bash
# 编辑文件
vim libs/core/langchain_core/my_module.py

# 添加测试
vim libs/core/tests/unit_tests/test_my_module.py

# 运行测试
pytest libs/core/tests/unit_tests/test_my_module.py

# 格式化代码
ruff format .

# Lint 检查
ruff check . --fix

# 类型检查
mypy .
```

### 3. 提交更改

遵循 **Conventional Commits** 格式：

```bash
# 提交格式：
# <type>(<scope>): <subject>
#
# type: feat, fix, docs, chore, refactor, test, style, perf
# scope: core, langchain, anthropic, openai, etc.
# subject: 简短描述（50字符以内）

git add .
git commit -m "feat(core): add support for streaming in RunnableParallel"

# 或者修复 bug
git commit -m "fix(openai): handle empty tool calls correctly"

# 或者文档更新
git commit -m "docs(core): improve Runnable docstrings"
```

**Commit Message 示例**：

```
feat(anthropic): support code_execution_20250825

- Add support for new code execution API
- Update message translators
- Add tests for code execution

Closes #12345
```

### 4. 推送并创建 Pull Request

```bash
# 推送到你的 fork
git push origin feat/my-new-feature

# 打开 GitHub，创建 Pull Request
# https://github.com/langchain-ai/langchain/compare
```

**PR 标题格式**（与 commit 相同）：

```
feat(core): add support for streaming in RunnableParallel
```

**PR 描述模板**：

```markdown
## 描述

简要描述这个 PR 的目的和解决的问题。

## 变更类型

- [ ] Bug 修复（非破坏性更改）
- [ ] 新功能（非破坏性更改）
- [ ] 破坏性更改
- [ ] 文档更新

## 测试

描述你如何测试这些更改：

- [ ] 添加了新的单元测试
- [ ] 所有现有测试通过
- [ ] 手动测试了以下场景：...

## 检查清单

- [ ] 代码遵循项目风格指南
- [ ] 进行了 self-review
- [ ] 添加了必要的注释
- [ ] 更新了文档
- [ ] 我的更改不会产生新的警告
- [ ] 添加了测试以证明我的修复有效或功能正常
- [ ] 新旧的单元测试都在本地通过

## 相关 Issue

Closes #issue_number
```

### 5. Code Review 和合并

- 等待维护者 review
- 根据反馈进行修改
- 所有检查通过后，维护者会合并你的 PR

---

## 扩展开发指南

### 创建自定义 Chat Model

```python
from typing import Any, List, Optional
from langchain_core.language_models.chat_models import BaseChatModel
from langchain_core.messages import BaseMessage, AIMessage
from langchain_core.outputs import ChatResult, ChatGeneration
from langchain_core.callbacks.manager import CallbackManagerForLLMRun


class MyCustomChatModel(BaseChatModel):
    """Custom chat model implementation.

    Example:
        .. code-block:: python

            model = MyCustomChatModel(api_key="...")
            response = model.invoke("Hello!")
    """

    api_key: str
    """API key for authentication."""

    model_name: str = "my-model-v1"
    """Name of the model to use."""

    @property
    def _llm_type(self) -> str:
        """Return type of llm."""
        return "my-custom-chat-model"

    def _generate(
        self,
        messages: List[BaseMessage],
        stop: Optional[List[str]] = None,
        run_manager: Optional[CallbackManagerForLLMRun] = None,
        **kwargs: Any,
    ) -> ChatResult:
        """Generate chat completions.

        Args:
            messages: List of messages to send to the model.
            stop: Stop sequences.
            run_manager: Callback manager for tracking.

        Returns:
            ChatResult containing the generated message.
        """
        # 1. 将消息转换为 API 格式
        api_messages = self._convert_messages(messages)

        # 2. 调用你的 API
        response = self._call_api(api_messages, stop=stop)

        # 3. 处理流式 token（如果支持）
        if run_manager:
            for token in response.get("tokens", []):
                run_manager.on_llm_new_token(token)

        # 4. 构造返回结果
        message = AIMessage(content=response["content"])
        generation = ChatGeneration(message=message)

        return ChatResult(generations=[generation])

    def _convert_messages(self, messages: List[BaseMessage]) -> List[dict]:
        """Convert LangChain messages to API format."""
        # 实现消息转换逻辑
        return [{"role": msg.type, "content": msg.content} for msg in messages]

    def _call_api(self, messages: List[dict], **kwargs) -> dict:
        """Call the external API."""
        # 实现 API 调用逻辑
        import requests

        response = requests.post(
            "https://api.example.com/chat",
            json={"messages": messages, **kwargs},
            headers={"Authorization": f"Bearer {self.api_key}"},
        )
        return response.json()
```

### 创建自定义 Tool

```python
from langchain_core.tools import tool


@tool
def custom_search_tool(query: str, max_results: int = 10) -> str:
    """Search for information on a specific topic.

    Args:
        query: The search query.
        max_results: Maximum number of results to return.

    Returns:
        Search results as a formatted string.
    """
    # 实现搜索逻辑
    results = perform_search(query, max_results)
    return format_results(results)


# 或者使用类的方式
from langchain_core.tools import BaseTool
from pydantic import Field


class CustomSearchTool(BaseTool):
    """Custom search tool."""

    name: str = "custom_search"
    description: str = "Search for information on a specific topic"

    api_key: str = Field(..., description="API key for search service")

    def _run(self, query: str, max_results: int = 10) -> str:
        """Synchronous implementation."""
        # 实现搜索逻辑
        pass

    async def _arun(self, query: str, max_results: int = 10) -> str:
        """Asynchronous implementation."""
        # 实现异步搜索逻辑
        pass
```

---

## 调试技巧

### 1. 启用详细日志

```python
import logging

logging.basicConfig(level=logging.DEBUG)

# 或者只启用 LangChain 日志
logging.getLogger("langchain").setLevel(logging.DEBUG)
logging.getLogger("langchain_core").setLevel(logging.DEBUG)
```

### 2. 使用 StdOut Callback

```python
from langchain_core.tracers import StdOutCallbackHandler

chain = llm | output_parser
result = chain.invoke("Hello", config={"callbacks": [StdOutCallbackHandler()]})
```

输出示例：

```
> Entering new LLMChain chain...
Prompt after formatting:
Hello

> Finished chain.
```

### 3. 使用 LangSmith 追踪

```python
import os

os.environ["LANGCHAIN_TRACING_V2"] = "true"
os.environ["LANGCHAIN_API_KEY"] = "your-api-key"
os.environ["LANGCHAIN_PROJECT"] = "my-debug-project"

# 现在所有运行都会自动追踪到 LangSmith
chain.invoke("Hello")

# 访问 https://smith.langchain.com 查看追踪
```

### 4. 打印中间步骤

```python
from langchain_core.runnables import RunnableLambda


def debug_print(x):
    print(f"Debug: {x}")
    return x


chain = (
    llm
    | RunnableLambda(debug_print)  # 打印 LLM 输出
    | output_parser
    | RunnableLambda(debug_print)  # 打印解析后的输出
)
```

### 5. 使用 Python Debugger

```python
import pdb

# 在你想调试的地方设置断点
pdb.set_trace()

# 或者使用 ipdb（更友好）
import ipdb
ipdb.set_trace()
```

---

## 常见问题

### Q1: 如何选择应该修改哪个包？

**A**: 遵循以下规则：

- **langchain-core**: 核心抽象、基础设施（Runnable、回调、跟踪器等）
- **langchain-classic**: 高级功能（Agents、Chains、Tools、Memory）
- **langchain-partners/***: 特定集成（OpenAI、Anthropic 等）
- **langchain-text-splitters**: 文本分割相关
- **langchain-cli**: CLI 工具

### Q2: PR 被拒绝了怎么办？

**A**:
1. 仔细阅读 reviewer 的反馈
2. 在本地进行修改
3. 运行所有测试和 lint
4. 提交新的 commit 或 amend 现有 commit
5. 推送更新

### Q3: 如何处理合并冲突？

```bash
# 拉取最新的 main 分支
git fetch upstream
git rebase upstream/main

# 解决冲突
# 编辑冲突文件，保留正确的代码

# 标记为已解决
git add .
git rebase --continue

# 强制推送（重写历史）
git push -f origin your-branch
```

### Q4: 测试失败怎么办？

1. **读取错误信息**: 仔细阅读失败的测试输出
2. **本地重现**: 在本地运行失败的测试
3. **隔离问题**: 只运行失败的测试
4. **调试**: 使用 `pdb` 或 print 语句
5. **修复**: 修改代码或测试
6. **验证**: 确保所有测试通过

```bash
# 只运行失败的测试
pytest tests/unit_tests/test_specific.py::test_failing_function -v
```

### Q5: 如何更新依赖？

```bash
# 使用 uv 更新依赖
cd libs/core
uv lock --upgrade-package package-name

# 或更新所有依赖
uv lock --upgrade
```

---

## 有用的资源

### 官方文档

- **LangChain 文档**: https://docs.langchain.com
- **API 参考**: https://reference.langchain.com
- **贡献指南**: https://docs.langchain.com/oss/python/contributing/overview
- **代码规范 (CLAUDE.md)**: /home/user/langchain/CLAUDE.md

### 社区

- **论坛**: https://forum.langchain.com
- **Discord**: https://discord.gg/langchain
- **Twitter**: https://twitter.com/langchainai
- **GitHub Discussions**: https://github.com/langchain-ai/langchain/discussions

### 工具

- **Ruff**: https://docs.astral.sh/ruff
- **MyPy**: https://mypy.readthedocs.io
- **Pytest**: https://docs.pytest.org
- **uv**: https://github.com/astral-sh/uv

---

**祝你在 LangChain 项目中开发愉快！🚀**

---

© 2025 LangChain 代码仓库分析项目
