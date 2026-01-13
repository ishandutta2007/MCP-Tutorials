# Chapter 6: Context Scopes

In Model-Centric Programming (MCP), the "context" is all the information you provide to the model to help it perform a specific task. As your applications become more complex, managing this context effectively becomes crucial. This is where "context scopes" come in.

Context scopes provide a way to organize and manage the different types of information you send to the model. They help you control what the model "knows" at different points in your application, making your prompts more efficient and your model's behavior more predictable.

## The Need for Scopes

Imagine you're building a chatbot that can answer questions about your company's products. You might want to provide the model with different types of information:

*   **General instructions:** "You are a helpful and friendly customer support agent."
*   **Product information:** A detailed description of each product.
*   **User's conversation history:** The previous messages in the current conversation.
*   **The user's current question:** The specific question the user is asking right now.

If you were to combine all of this information into a single, massive prompt for every user message, it would be inefficient and could confuse the model.

Context scopes allow you to separate this information into logical groups and provide only the relevant context for each interaction.

## Common Context Scopes

While the specific implementation of context scopes can vary, most MCP frameworks support a few common types:

*   **System Scope:** This scope is used for providing high-level instructions, personas, and other information that should apply to all interactions with the model. The "You are a helpful and friendly customer support agent" instruction would be a good candidate for the system scope.
*   **Conversation Scope:** This scope is used to maintain the history of the current conversation. This allows the model to understand the context of the user's questions and provide more relevant answers.
*   **User Scope:** This scope contains the user's most recent input, such as their current question or command.
*   **Tool Scope:** As we'll see in a later chapter, this scope is used to provide the model with information about the external tools it can use.
*   **Data Scope:** This scope is used for providing large amounts of data to the model, such as a document to be summarized or a knowledge base to answer questions from.

## Context Scopes in Action

Let's see how these scopes might be used in our customer support chatbot example.

For each user message, we would send the following context to the model:

1.  **System Scope:**
    *   "You are a helpful and friendly customer support agent for the 'Gadgetron' company."
    *   "Your goal is to answer user questions about our products."

2.  **Data Scope:**
    *   A JSON object containing the details of all Gadgetron products.

3.  **Conversation Scope:**
    *   The last 10 messages exchanged between the user and the chatbot.

4.  **User Scope:**
    *   The user's latest message (e.g., "How much does the 'SuperWidget' cost?").

By organizing the context in this way, we ensure that the model has all the information it needs to answer the user's question, without overwhelming it with irrelevant details.

## Benefits of Using Context Scopes

*   **Efficiency:** By sending only the necessary context, you can reduce the size of your prompts, which can lead to faster response times and lower costs.
*   **Modularity:** Scopes allow you to separate your context into reusable components. For example, you could have different system prompts for different chatbot personas.
*   **Maintainability:** Organizing your context into scopes makes your code easier to read, understand, and maintain.
*   **Improved Performance:** Providing a clear and well-structured context can help the model focus on the relevant information and produce more accurate results.

## Next Steps

Now that you understand how to organize the context you provide to the model, the next chapters will dive into the details of what to put in that context. We'll start with "System Prompts" in the next chapter.
