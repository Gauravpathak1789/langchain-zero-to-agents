# 🦜🔗 LangChain: From Basics to AI Agents

A hands-on collection of code showing how to build LLM applications
with LangChain, starting with a single model call and progressing
to agents that use tools to complete tasks.

## 🚀 What's Inside

| Module | What it demonstrates |
|---|---|
| Models | Working with LLMs, chat models and embeddings |
| Prompts | Reusable, dynamic prompt templates |
| Structured Output | Getting reliable, typed responses from LLMs |
| Chains | Sequential, parallel and conditional pipelines |
| RAG | Document loading, splitting, vector stores and retrieval |
| Tools | Connecting LLMs to functions and external APIs |
| Agents | LLMs that decide which tool to use and when |

## 🛠️ Tech Stack

Python · LangChain · [LLM providers] · [Vector database]

## 🧩 Runnables: The Heart of LangChain

Prompts, models, output parsers and retrievers all do different jobs,
but they share one interface: the **Runnable**. This lets them snap
together like LEGO blocks.

### Common Methods

| Method | Purpose |
|---|---|
| `invoke()` | One input, one output |
| `batch()` | Many inputs at once |
| `stream()` | Output in chunks as it arrives |
| `ainvoke()` | Async version of `invoke()` |

### OOP Behind Runnables

- **Abstraction:** `Runnable` is an abstract base class that defines a common contract.
- **Inheritance:** Components inherit shared behaviour, such as a default `batch()`.
- **Polymorphism:** Every component answers to `invoke()` in its own way.
- **Composition:** Small Runnables combine into a bigger one, which is also a Runnable.
- **Operator overloading:** `__or__` makes the `|` syntax work.

### A Simplified Implementation

```python
from abc import ABC, abstractmethod

class Runnable(ABC):
    @abstractmethod
    def invoke(self, value):
        pass

    def __or__(self, other):
        return Sequence(self, other)

class Sequence(Runnable):
    def __init__(self, first, second):
        self.first, self.second = first, second

    def invoke(self, value):
        return self.second.invoke(self.first.invoke(value))
```

### Building Blocks

- `RunnableSequence`: runs steps one after another
- `RunnableParallel`: runs steps side by side on the same input
- `RunnableBranch`: chooses a path based on a condition
- `RunnableLambda`: turns a Python function into a Runnable
- `RunnablePassthrough`: forwards the input unchanged

## 💡 Key Learnings

### How OOP Saved LangChain from Complexity

LangChain kept adding components, and then special chains to connect
them, such as `LLMChain`, `SequentialChain` and `RetrievalQA`. The
library grew large and harder to learn, because components did not
share one way of being called, so they could not easily connect.

Runnables solved this with OOP. A common abstract class sets the rule
that each component must implement `invoke()`. Each one keeps its own
internal logic, but all look the same from outside. Instead of a new
chain class for every combination, the same building blocks can be
joined in many ways.

**What I understood:** OOP is more than writing classes. A well-designed
shared interface keeps a growing system simple and connected.

### One Interface Connects Everything

The output of one step becomes the input of the next:

```text
Input (dict) → Prompt → Model → Parser → Output (string)
```

```python
chain = prompt | model | parser
chain.invoke({"topic": "AI"})
```

### Why This Design Is Powerful

- **Plug and play:** swap one model for another without rewriting the chain.
- **Composable:** a chain is itself a Runnable, so it can sit inside a bigger chain.
- **Consistent:** `invoke()`, `batch()` and `stream()` work on the whole chain.
- **Extensible:** my own functions can join using `RunnableLambda`.

This is the principle of **"program to an interface, not an
implementation"** in action.

### LangChain Changes Fast

| Older approach | Current approach |
|---|---|
| `LLMChain` | `prompt \| model \| parser` |
| `predict()` | `invoke()` |
| `get_relevant_documents()` | `invoke()` |
| `initialize_agent()` | `create_agent()` |

**Takeaway:** check the current docs and pin package versions in `requirements.txt`.
