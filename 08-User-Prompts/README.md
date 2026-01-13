# Chapter 8: User Prompts

While the system prompt sets the overall stage, the "user prompt" is the specific instruction or question that the user provides in each turn of the conversation. Crafting effective user prompts is just as important as writing a good system prompt.

This chapter will cover best practices for structuring user prompts to get the most accurate and relevant responses from your AI model.

## The Role of the User Prompt

The user prompt is the primary driver of the conversation. It tells the model what the user wants to do *right now*. A well-designed user prompt can guide the model towards the desired output and prevent misunderstandings.

In Model-Centric Programming (MCP), we often have control over how the user's raw input is transformed into the final user prompt that gets sent to the model. This allows us to add context and structure to the user's request.

## Structuring User Prompts

Here are some techniques for structuring user prompts effectively:

### 1. Be Specific and Unambiguous

The more specific your prompt, the better the model will be able to understand your intent.

*   **Vague Prompt:** "Tell me about this product."
*   **Specific Prompt:** "Summarize the key features of the 'SuperWidget' and list its technical specifications."

### 2. Provide Context

Don't assume the model knows everything. Provide any relevant context that the model might need to answer the question accurately.

*   **Prompt without Context:** "What's the best way to get to the airport?"
*   **Prompt with Context:** "I'm currently at 123 Main Street in San Francisco. What's the best way to get to San Francisco International Airport (SFO) from here, assuming I want to arrive by 3 PM on a weekday?"

### 3. Use Clear Formatting

If your prompt contains multiple parts, use formatting (like headings, bullet points, or special markers) to make it easier for the model to parse.

*   **Poorly Formatted Prompt:** "I need a summary of this article and also a list of the people mentioned and their affiliations."
*   **Well-Formatted Prompt:**

    ```
    Please perform the following tasks on the article provided below:

    **Task 1: Summarize**
    Provide a one-paragraph summary of the article.

    **Task 2: Extract People**
    List all the people mentioned in the article, along with their professional affiliations.

    **Article:**
    [... a long article ...]
    ```

### 4. Prime the Model for the Desired Output

You can often guide the model towards the desired output format by starting the response for it.

*   **Prompt:** "Translate the following English phrase to French: 'Hello, how are you?'"
*   **Prompt with Priming:** "Translate the following English phrase to French:

    English: 'Hello, how are you?'
    French:"

This simple addition makes it very clear to the model what it should do next.

## Combining User Prompts with Other Context

Remember that the user prompt is just one piece of the puzzle. It's used in conjunction with the system prompt, conversation history, and other context scopes to provide the model with a complete picture.

The techniques you've learned in this chapter will help you create user prompts that are clear, effective, and lead to better results from your AI model.

In the next chapter, we'll take a big leap forward and explore how to give your model "superpowers" by integrating it with external tools.
