# Chapter 5: Schema Definition

In Model-Centric Programming (MCP), the schema is a critical component that defines the "contract" between your application and the AI model. It provides a structured way to describe the inputs your application will provide and the outputs it expects from the model.

This chapter will explore the importance of schemas, how to define them, and how they enable more reliable and predictable interactions with AI models.

## Why Use Schemas?

While you can interact with some models using unstructured text prompts, using a schema offers several significant advantages:

*   **Clarity and Predictability:** A schema makes your intentions explicit. It tells the model exactly what kind of data you're providing and what format you expect in return. This reduces ambiguity and leads to more consistent results.
*   **Data Validation:** Schemas allow for automatic validation of both inputs and outputs. This helps catch errors early and ensures that the data flowing through your application is well-formed.
*   **Structured Outputs:** For many applications, you need the model to produce structured data (like JSON or a specific object format) rather than just free-form text. Schemas are the key to achieving this.
*   **Tool Integration:** As we'll see in a later chapter, schemas are essential for integrating external tools and APIs with your model.
*   **Improved Developer Experience:** A well-defined schema serves as documentation for your model's capabilities, making it easier for developers to understand and use.

## Defining a Schema

In MCP, a schema is typically defined using a data serialization format like JSON or YAML. The exact syntax may vary depending on the specific MCP framework or platform you're using, but the core concepts are generally the same.

A schema usually consists of two main parts:

*   **Input Schema:** Describes the data that your application will provide to the model.
*   **Output Schema:** Describes the data that your application expects the model to generate.

### Example: A Simple Schema

Let's revisit our "greeter" application from the previous chapter. A more formal schema for this task might look like this in JSON:

```json
{
  "input": {
    "type": "object",
    "properties": {
      "language": {
        "type": "string",
        "description": "The language to generate the greeting in."
      }
    },
    "required": ["language"]
  },
  "output": {
    "type": "object",
    "properties": {
      "greeting": {
        "type": "string",
        "description": "The generated greeting message."
      }
    },
    "required": ["greeting"]
  }
}
```

This schema clearly defines:

*   The input is an object with a required `language` property of type `string`.
*   The output is an object with a required `greeting` property of type `string`.

### Example: A More Complex Schema

Now, let's consider a more advanced example: an application that extracts key information from a block of text.

```json
{
  "input": {
    "type": "object",
    "properties": {
      "text": {
        "type": "string",
        "description": "The text to extract information from."
      }
    },
    "required": ["text"]
  },
  "output": {
    "type": "object",
    "properties": {
      "summary": {
        "type": "string",
        "description": "A brief summary of the text."
      },
      "keywords": {
        "type": "array",
        "items": {
          "type": "string"
        },
        "description": "A list of keywords from the text."
      },
      "sentiment": {
        "type": "string",
        "enum": ["positive", "negative", "neutral"],
        "description": "The overall sentiment of the text."
      }
    },
    "required": ["summary", "keywords", "sentiment"]
  }
}
```

This schema tells the model to perform three different tasks: summarize the text, extract keywords, and determine the sentiment. By defining this in the schema, we can get a structured JSON object back from the model, which is much easier to work with in our application code.

## The Power of Schemas

As you can see, schemas are a powerful tool for controlling the behavior of AI models and integrating them into your applications. They are a cornerstone of the MCP paradigm and a key to building robust, reliable, and predictable AI-powered systems.

In the next chapter, we'll discuss "Context Scopes," which allow you to manage and organize the different types of context you provide to your model.
