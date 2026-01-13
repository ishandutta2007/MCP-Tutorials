# Chapter 9: Tool Integration

So far, our AI model has been limited to the information provided in its context. But what if we want our application to interact with the outside world? To fetch real-time data, send emails, or control other software?

This is where "tool integration" comes in. By giving our model access to external tools, we can transform it from a simple text generator into a powerful agent that can take action.

## What are Tools?

In the context of Model-Centric Programming (MCP), a "tool" is any function, API, or service that the model can call to perform a specific task. Examples of tools include:

*   A function that retrieves the current weather for a given location.
*   An API that sends an email to a specified recipient.
*   A service that performs a web search.
*   A function that queries a database.
*   A tool that controls a smart home device.

By integrating tools, you can create applications that are more capable, dynamic, and useful.

## How Tool Integration Works

The process of tool integration in MCP typically involves the following steps:

1.  **Tool Definition:** You first define the tools that are available to the model. This is done using a schema that describes the tool's name, its purpose, its input parameters, and its output format.
2.  **Tool Selection:** When the user makes a request, the model analyzes the request and decides if any of the available tools can help. For example, if the user asks, "What's the weather in London?", the model might decide to use the `get_weather` tool.
3.  **Tool Invocation:** If the model decides to use a tool, it will generate a special "tool call" object that specifies the name of the tool to use and the parameters to pass to it.
4.  **Tool Execution:** Your application code receives this tool call object, executes the corresponding tool (i.e., calls the actual function or API), and gets the result.
5.  **Response Generation:** Your application then sends the result of the tool execution back to the model. The model uses this result to generate a final response to the user.

## Example: A Weather Tool

Let's imagine we have a Python function that can get the current weather:

```python
def get_weather(location: str) -> str:
    """Gets the current weather for a given location."""
    # In a real application, this would call a weather API
    if "london" in location.lower():
        return "It's currently 15°C and cloudy in London."
    elif "paris" in location.lower():
        return "It's currently 20°C and sunny in Paris."
    else:
        return "Sorry, I don't know the weather for that location."
```

Now, let's define a schema for this tool so that our AI model can use it:

```json
{
  "name": "get_weather",
  "description": "Gets the current weather for a given location.",
  "input_schema": {
    "type": "object",
    "properties": {
      "location": {
        "type": "string",
        "description": "The city or location to get the weather for."
      }
    },
    "required": ["location"]
  },
  "output_schema": {
    "type": "string",
    "description": "A description of the current weather."
  }
}
```

We would provide this schema to the model in the "tool scope" of our context.

Now, if the user asks, "What's the weather like in London today?", the model might generate a tool call like this:

```json
{
  "tool_name": "get_weather",
  "parameters": {
    "location": "London"
  }
}
```

Our application would then execute the `get_weather("London")` function, get the result ("It's currently 15°C and cloudy in London."), and send it back to the model. The model would then generate a user-friendly response, such as: "The weather in London is currently 15°C and cloudy."

## The Power of Tools

Tool integration is a game-changer for building AI applications. It allows you to:

*   **Access Real-Time Information:** Get up-to-the-minute data from APIs and web services.
*   **Perform Actions:** Send emails, create calendar events, or control other software.
*   **Overcome Knowledge Cutoffs:** Access information that wasn't available in the model's training data.
*   **Build More Complex Workflows:** Chain multiple tool calls together to perform sophisticated tasks.

In the next chapter, we'll explore "Few-shot Examples," a technique for teaching the model how to perform new tasks without retraining it.
