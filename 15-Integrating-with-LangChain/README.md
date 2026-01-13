# Chapter 15: Integrating with LangChain

While Model-Centric Programming (MCP) is a conceptual paradigm, it's often implemented using existing libraries and frameworks. LangChain is one of the most popular open-source frameworks for building applications with language models, and its features align very well with the principles of MCP.

This chapter will provide a high-level overview of how you can apply your MCP knowledge when working with LangChain.

## LangChain and MCP: A Natural Fit

LangChain provides a rich set of tools and abstractions that make it easier to build complex AI applications. Many of these features map directly to the core concepts of MCP:

*   **Models:** LangChain provides a consistent interface for interacting with a wide variety of language models from different providers.
*   **Prompts:** LangChain has a powerful prompt templating system that allows you to create complex and dynamic prompts, similar to the context scopes we've discussed.
*   **Chains:** The core concept of a "chain" in LangChain is very similar to the MCP workflow. A chain is a sequence of operations that takes an input, processes it through a series of steps (often involving a model), and produces an output.
*   **Tools:** LangChain has a built-in concept of "tools" that is very similar to the tool integration we covered in a previous chapter.
*   **Agents:** LangChain's "agents" are a perfect example of MCP in action. An agent is a system that uses a language model to decide which tools to use to accomplish a given task.

## Mapping MCP Concepts to LangChain

Let's look at how some of the MCP concepts we've learned about can be implemented using LangChain:

| MCP Concept         | LangChain Equivalent                                                                                                       |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| **Schema**          | **Pydantic Models:** You can use Pydantic models to define the input and output schemas for your chains and tools.         |
| **System Prompt**   | **`SystemMessagePromptTemplate`:** LangChain provides a specific class for system messages in your prompt templates.         |
| **User Prompt**     | **`HumanMessagePromptTemplate`:** This class is used to represent the user's input in a prompt template.                      |
| **Few-shot Examples** | **`FewShotPromptTemplate`:** LangChain has a dedicated template for creating few-shot prompts.                               |
| **Tool Integration**| **`@tool` decorator:** You can easily turn any Python function into a tool that your LangChain agent can use.               |
| **Response Shaping**| **Output Parsers:** LangChain's output parsers can be used to parse the model's output into a structured format.             |

## Example: A LangChain Agent

Let's sketch out what a simple LangChain agent might look like, using the concepts we've learned.

```python
from langchain.agents import tool
from langchain_openai import ChatOpenAI
from langchain.prompts import ChatPromptTemplate, SystemMessagePromptTemplate, HumanMessagePromptTemplate
from langchain.agents import AgentExecutor, create_openai_tools_agent

# 1. Define a tool
@tool
def get_weather(location: str) -> str:
    """Gets the current weather for a given location."""
    # ... (implementation of the weather tool) ...
    return "It's sunny in " + location

# 2. Define a prompt template (with system and user prompts)
prompt = ChatPromptTemplate.from_messages([
    ("system", "You are a helpful assistant."),
    ("human", "{input}"),
    ("placeholder", "{agent_scratchpad}"),
])

# 3. Initialize the model and tools
llm = ChatOpenAI(model="gpt-4-turbo", temperature=0)
tools = [get_weather]

# 4. Create the agent
agent = create_openai_tools_agent(llm, tools, prompt)

# 5. Create the agent executor
agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

# 6. Run the agent
agent_executor.invoke({"input": "What's the weather in Paris?"})
```

This example demonstrates how LangChain provides a structured way to implement the core principles of MCP: defining tools, creating prompts, and using a model to orchestrate the interaction between them.

## A Powerful Combination

By combining the conceptual framework of MCP with the practical tools and abstractions of LangChain, you can build sophisticated, robust, and maintainable AI applications.

As you continue your journey with MCP, we encourage you to explore the LangChain documentation and see how you can apply the principles you've learned in this course to build your own powerful AI agents.

In the next chapter, we'll look at another popular framework for building AI applications: LlamaIndex.
