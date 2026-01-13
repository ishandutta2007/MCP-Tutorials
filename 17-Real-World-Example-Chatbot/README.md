# Chapter 17: Real-World Example: Chatbot

Throughout this course, we've explored the various concepts and techniques of Model-Centric Programming (MCP). Now, let's put it all together and design a real-world chatbot application.

This chapter will walk you through the process of designing a customer support chatbot for an e-commerce company, applying the MCP principles we've learned along the way.

## 1. Defining the Goal and Scope

First, let's define the goal of our chatbot.

**Goal:** To provide fast and accurate answers to customer questions about products, orders, and shipping.

**Scope:** The chatbot should be able to:

*   Answer questions about product specifications, price, and availability.
*   Track the status of a user's order.
*   Provide shipping information and estimates.
*   Hand off the conversation to a human agent if it's unable to help.

## 2. Designing the MCP Stack

Now, let's design the components of our MCP stack.

### Model

We'll use a powerful, general-purpose language model that has good reasoning and instruction-following capabilities.

### Schema and Tools

We'll need several tools to handle the different tasks our chatbot needs to perform. Here are the schemas for our tools:

*   **`get_product_info(product_name: str)`:** Retrieves product information from the company's product database.
*   **`get_order_status(order_id: str)`:** Retrieves the status of an order from the order management system.
*   **`get_shipping_info(order_id: str)`:** Retrieves shipping and tracking information for an order.
*   **`escalate_to_human()`:** Transfers the conversation to a human support agent.

### System Prompt

Our system prompt will define the chatbot's persona and provide its core instructions.

```
You are "SupportBot," a friendly and efficient customer support agent for the "GadgetStore" e-commerce website. Your goal is to help users with their questions about products, orders, and shipping.

- Be polite and professional at all times.
- Use the provided tools to answer user questions.
- If you don't know the answer to a question or are unable to help, use the `escalate_to_human` tool.
- Do not make up information. If the information is not available through your tools, admit that you don't know.
```

### Context Scopes

We'll use the following context scopes:

*   **System Scope:** Contains the system prompt.
*   **Tool Scope:** Contains the schemas for our four tools.
*   **Conversation Scope:** Maintains the history of the current conversation.
*   **User Scope:** Contains the user's latest message.

## 3. The Workflow

Here's how our chatbot would handle a typical user request:

1.  The user sends a message (e.g., "Where is my order?").
2.  The application receives the message and assembles the context, including the system prompt, tool schemas, and conversation history.
3.  The context is sent to the language model.
4.  The model analyzes the user's request and the available tools. It recognizes that the `get_order_status` tool is the most appropriate tool to use.
5.  The model generates a tool call for `get_order_status`. It might need to ask the user for their order ID if it's not already in the conversation history.
6.  The application executes the `get_order_status` tool, which queries the company's database and returns the order status.
7.  The tool's output is sent back to the model.
8.  The model uses the order status information to generate a user-friendly response (e.g., "Your order #12345 has been shipped and is expected to arrive on Friday.").
9.  The response is displayed to the user.

## 4. Iteration and Refinement

Once we have a working prototype, we can start to iterate and refine it.

*   **Testing:** We'll test the chatbot with a wide variety of user questions and scenarios to identify any weaknesses or areas for improvement.
*   **Adding Few-shot Examples:** We might add few-shot examples to teach the chatbot how to handle ambiguous or tricky questions.
*   **Improving Prompts:** We can refine our system and user prompts to improve the chatbot's performance.
*   **Adding New Tools:** As we identify new user needs, we can add new tools to expand the chatbot's capabilities.

## A Blueprint for Success

This chapter has provided a high-level blueprint for building a real-world chatbot using the MCP paradigm. By following this structured, model-centric approach, you can create chatbots that are more capable, reliable, and helpful.

In the next chapter, we'll look at another real-world example: a Retrieval-Augmented Generation (RAG) system.
