---
type: "Getting Started"
title: "LangChain Repository Quick Start"
description: "Entry point for engineers: orient to the monorepo structure, run first tests, understand what to edit for common tasks, and route to major development areas."
tags: [quickstart, getting-started, monorepo, setup, development, first-steps, cli-reference]
verified:
  - by: openwiki/0.5.0
    at: 2026-12-01T08:22:28.733Z
sources:
  - id: openwiki-source-4d1645cb6317345817452838
    resource: repo://.pre-commit-config.yaml
  - id: openwiki-source-8e384445ccfbaf00747b3e18
    resource: repo://libs/core/langchain_core/__init__.py
  - id: openwiki-source-96c73d2c05223b0b46abdbe9
    resource: repo://libs/core/langchain_core/callbacks/__init__.py
  - id: openwiki-source-c52037e7b642f7ac5a7642a8
    resource: repo://libs/core/langchain_core/language_models/chat_models.py
  - id: openwiki-source-0f6ea1dd09fb4675ff4112b1
    resource: repo://libs/core/langchain_core/messages/__init__.py
  - id: openwiki-source-e7908d069731cffec228727e
    resource: repo://libs/core/langchain_core/output_parsers/__init__.py
  - id: openwiki-source-c46a1d181ab64e61460c84c6
    resource: repo://libs/core/langchain_core/prompts/__init__.py
  - id: openwiki-source-65071982a626569c8820a34b
    resource: repo://libs/core/langchain_core/runnables/__init__.py
  - id: openwiki-source-7c4bed110359f4f5c7847c8b
    resource: repo://libs/core/langchain_core/tools/__init__.py
  - id: openwiki-source-8f1875229ad4a704c8e20a06
    resource: repo://libs/core/Makefile
  - id: openwiki-source-3486a94e6eb23a78271a5bfb
    resource: repo://libs/core/pyproject.toml
  - id: openwiki-source-47db752fe27393d5d4825827
    resource: repo://libs/langchain_v1/langchain/__init__.py
  - id: openwiki-source-71e882e1ac9757ea8e959a7c
    resource: repo://libs/langchain_v1/langchain/agents/factory.py
  - id: openwiki-source-07e634f5cd5f00c636010306
    resource: repo://libs/langchain_v1/langchain/agents/middleware/__init__.py
  - id: openwiki-source-b09b1477098d69af6abaa5b4
    resource: repo://libs/langchain_v1/langchain/chat_models/__init__.py
  - id: openwiki-source-49fbcc45434b619b68220bf9
    resource: repo://libs/Makefile
  - id: openwiki-source-1e66a9da38565f8901e651f4
    resource: repo://libs/partners/openai/langchain_openai/__init__.py
  - id: openwiki-source-48ce5ee900993294d349b4e8
    resource: repo://libs/standard-tests/langchain_tests/__init__.py
generated: { by: "openwiki/0.5.0", at: "2026-12-01T08:22:28.733Z" }
---

## Welcome to LangChain Development

LangChain is the agent engineering platform—a framework for building LLM-powered applications with composable abstractions, provider integrations, and orchestration primitives. This page guides you through the monorepo structure, essential setup, common dev tasks, and routing to deeper documentation.

**New to the repo?** Start with [Installation & Setup](#installation--setup), then jump to [Quick Navigation](#quick-navigation-to-major-areas) to find what you need to work on.

**Want a complete tour?** See [Architecture Overview](/openwiki/architecture.md) for system design, [Dev Commands](/openwiki/operations/dev-commands.md) for detailed CLI reference, and [Source Map](/openwiki/source-map.md) to locate code by topic.

## Monorepo Overview

LangChain is organized as a **three-layer architecture** in `/libs/`:

```
/libs/
├── core/              # langchain-core (v1.8.6): Base abstractions (Runnable, BaseChatModel, tools, prompts, messages)
├── langchain/         # langchain-classic (v1.1.0): Legacy orchestration layer (no new features)
├── langchain_v1/      # langchain (v1.5.2): Agent orchestration, factory, middleware
├── partners/          # Provider-specific integrations (OpenAI, Anthropic, Ollama, etc.)
├── standard-tests/    # Shared test suites for component conformance
├── text-splitters/    # Text splitting utilities
├── model-profiles/    # LLM metadata and capability profiles
└── Makefile           # Monorepo-level build targets
```

### When to Edit Each Layer

| Layer | Edit when you are… | Key files |
|-------|-----|-----------|
| **core** | Adding or modifying base abstractions and core interfaces: `Runnable`, `BaseChatModel`, messages, tools, prompts, callbacks, output parsers. | `libs/core/langchain_core/` |
| **langchain** | Working on legacy features in langchain-classic (mostly read-only; new features go to langchain_v1). | `libs/langchain/langchain_classic/` |
| **langchain_v1** | Building agent factory features (`create_agent`), middleware composition, model initialization (`init_chat_model`), or high-level orchestration. | `libs/langchain_v1/langchain/agents/factory.py`, `libs/langchain_v1/langchain/chat_models/base.py` |
| **partners/{name}** | Adding a new LLM provider (OpenAI, Anthropic, etc.), implementing `ChatModel`, handling message conversion, or adding provider-specific features (streaming, tool calling, structured output). | `libs/partners/{provider}/langchain_{provider}/chat_models/base.py` |
| **standard-tests** | Defining reusable test suites and test fixtures for evaluating chat models, embeddings, and tools across all providers. | `libs/standard-tests/langchain_tests/` |
| **model-profiles** | Publishing model metadata, capability profiles, context windows, and supported features for discovery by `init_chat_model`. | `libs/model-profiles/langchain_model_profiles/` |

## Installation & Setup

### Clone the Repository

```bash
git clone https://github.com/langchain-ai/langchain.git
cd langchain
```

### Install Dependencies with `uv`

The monorepo uses `uv` for fast, deterministic dependency resolution. Install it once:

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh

# Windows
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"

# Or via Homebrew
brew install uv
```

Then sync all dependencies in your package:

```bash
# From any libs/ subdirectory, install all groups (test, lint, type, typing, dev)
uv sync --all-groups

# Or install only what you need
uv sync --group test          # For running tests
uv sync --group test_integration  # For integration tests with VCR cassettes
uv sync --group lint          # For ruff formatting
uv sync --group typing        # For mypy type checking
uv sync --group dev           # For dev tools (Jupyter, setuptools, etc.)
```

### Pre-Commit Hooks

Install git hooks to enforce code quality automatically:

```bash
pre-commit install

# To manually run all hooks
pre-commit run --all-files

# To run a specific hook
pre-commit run ruff --all-files
```

Pre-commit hooks run:
- YAML/TOML syntax validation
- Text normalization and trailing whitespace fixes
- **Per-package formatting and linting** (ruff, mypy)
- **Version consistency checks** across `pyproject.toml` files

See [Dev Commands](/openwiki/operations/dev-commands.md) for more pre-commit details.

## Common Development Tasks

### Run Unit Tests

```bash
# From any package directory (libs/core, libs/langchain_v1, etc.)
make test

# Run a specific test file
make test TEST_FILE=tests/unit_tests/agents/test_factory.py

# Run tests in watch mode (auto-rerun on file changes)
make test_watch

# Run extended tests (marked @pytest.mark.requires)
make extended_tests
```

**Key details:**
- Tests run with **socket restrictions** (`--disable-socket`) to prevent accidental network calls
- Tests run **in parallel** via pytest-xdist (`-n auto`)
- LangSmith tracing variables are unset to keep tests isolated
- Typical test path mirrors source: `langchain_core/runnables/base.py` → `tests/unit_tests/runnables/test_base.py`

### Format and Lint

```bash
# Format all Python files (ruff)
make format

# Check linting issues (ruff, mypy)
make lint

# Type checking only (mypy)
make type

# Format only changed files (git diff against main)
make format_diff
```

**Tools used:**
- **ruff**: Fast Python linter and formatter (replaces black, isort, flake8). Run via `uv run --group lint`
- **mypy**: Static type checker. Run via `uv run --group typing`
- Both are integrated into pre-commit hooks and make targets

### Run Integration Tests

Integration tests call real model APIs with recorded responses (VCR cassettes):

```bash
# From any package directory
make integration_tests

# Run a specific integration test
make integration_tests TEST_FILE=tests/integration_tests/test_specific.py

# Record new cassettes (requires API credentials in .env)
make integration_tests RECORD=true
```

See [Integration Testing](/openwiki/testing/integration-tests.md) for detailed cassette management.

## Quick Navigation to Major Areas

This routing table directs you to the right documentation for different tasks:

| Task | Go To | Why |
|------|-------|-----|
| **Build an agent** | [Agent Factory](/openwiki/agent-factory.md) + [create_agent workflow](/openwiki/workflows/agent-execution.md) | Understanding how `create_agent()` constructs state graphs and handles middleware |
| **Add agent middleware** | [Middleware](/openwiki/reference/middleware.md) + [Middleware Workflow](/openwiki/workflows/middleware.md) | Intercepting model calls, tool execution, and agent lifecycle |
| **Initialize a chat model** | [Chat Models](/openwiki/chat-models.md) + [Model Initialization Workflow](/openwiki/workflows/model-initialization.md) | Using `init_chat_model()` for dynamic provider discovery |
| **Add a new LLM provider** | [Partner Pattern](/openwiki/integrations/partner-pattern.md) | Implementing `ChatModel` and integrating with LangChain |
| **Build with OpenAI** | [OpenAI Provider Integration](/openwiki/integrations/openai-provider.md) | ChatOpenAI, function calling, structured output, Azure support |
| **Build with MCP** | [MCP Integration](/openwiki/integrations/mcp-integration.md) | Connecting to Model Context Protocol servers |
| **Chain and compose** | [Composability](/openwiki/concepts/runnables.md) + [Composability Workflow](/openwiki/workflows/composability.md) | Using Runnables for composable, reusable computation |
| **Structure responses** | [Structured Output Workflow](/openwiki/workflows/structured-output.md) | Deterministic response marshaling via response_format |
| **Handle callbacks** | [Callbacks Concept](/openwiki/concepts/callbacks.md) | Observability and event streaming |
| **Understand messages** | [Messages Concept](/openwiki/concepts/messages.md) | Message types, role-based routing, metadata |
| **Use tools** | [Tools Concept](/openwiki/concepts/tools.md) | BaseTool interface, schema generation, async execution |
| **Understand prompts** | [Prompts Concept](/openwiki/concepts/prompts.md) | Prompt templates, variable substitution, composition |
| **Write tests** | [Unit Testing](/openwiki/testing/unit-tests.md) + [Integration Testing](/openwiki/testing/integration-tests.md) | Test structure, mocking, fixtures, cassettes |
| **Find code** | [Source Map](/openwiki/source-map.md) | Quick lookup by concept or workflow |
| **Dive deep on architecture** | [Architecture](/openwiki/architecture.md) | System design, dependencies, component responsibilities |

## Key Concepts at a Glance

### Three Layers—Stability and Specialization

**langchain-core** (v1.8.6) defines stable abstractions that all implementations follow:
- **Runnable[Input, Output]**: Composable units of computation (invoke, stream, batch, async variants)
- **BaseChatModel**: Provider-agnostic chat model interface
- **Messages**: Canonical message types (AIMessage, UserMessage, ToolMessage, etc.)
- **BaseTool**: Tool abstraction with schema generation
- **Prompts**: Template system with variable substitution
- **Callbacks**: Observability and event streaming

**langchain** (v1.5.2) provides high-level orchestration using LangGraph:
- **Agent Factory** (`create_agent`): Builds compiled state graphs that call tools in loops
- **Middleware System**: Pluggable hooks for intercepting model calls, tool execution, and lifecycle events
- **Model Initialization** (`init_chat_model`): Dynamic provider discovery from "provider:model" identifiers

**partners** (langchain-openai, langchain-anthropic, etc.):
- Implement core abstractions for specific providers
- Released independently from core
- Automatically discovered and loaded via `init_chat_model`

This layering ensures:
- **Stability**: Core abstractions rarely change, allowing provider implementations to evolve
- **Interoperability**: Any LLM provider can be swapped by implementing one interface
- **Independent Release Cadence**: Partners can innovate without core dependencies

## Next Steps

1. **Run your first test**: `cd libs/core && make test`
2. **Build a simple agent**: Read [Agent Execution Workflow](/openwiki/workflows/agent-execution.md)
3. **Explore a provider**: Check [OpenAI Provider Integration](/openwiki/integrations/openai-provider.md)
4. **Extend with middleware**: See [Middleware Composition](/openwiki/reference/middleware.md)
5. **Deep dive**: Explore specific topics via the [Source Map](/openwiki/source-map.md)

## Useful Links

- **Main Documentation**: [LangChain Docs](https://docs.langchain.com/)
- **GitHub Repository**: [langchain-ai/langchain](https://github.com/langchain-ai/langchain)
- **LangSmith Console**: [LangSmith](https://smith.langchain.com/)
- **LangGraph Docs**: [LangGraph Documentation](https://langchain-ai.github.io/langgraph/)

Happy coding! For questions, check the [LangChain Discord](https://discord.gg/langchain) or open an issue on GitHub.
