# Chapter 10: Few-shot Examples

One of the most remarkable capabilities of modern AI models is their ability to learn new tasks from just a handful of examples. This is called "few-shot learning," and it's a powerful technique in Model-Centric Programming (MCP) for guiding the model's behavior without the need for extensive retraining.

This chapter will introduce you to the concept of few-shot examples and show you how to use them to improve the performance of your MCP applications.

## What are Few-shot Examples?

Few-shot examples are, quite simply, examples of the task you want the model to perform. You provide these examples as part of the context (usually in the user or data scope), and the model uses them to "learn" the pattern and apply it to new inputs.

Each example typically consists of an "input" and the corresponding desired "output."

## Why Use Few-shot Examples?

Few-shot examples are useful for a variety of purposes:

*   **Teaching New Tasks:** You can teach the model to perform novel tasks that it wasn't explicitly trained on.
*   **Specifying Output Formats:** By providing examples of the desired output format, you can guide the model to produce structured data or to follow a specific template.
*   **Improving Accuracy:** For complex tasks, providing a few examples can significantly improve the accuracy and reliability of the model's responses.
*   **Controlling Tone and Style:** You can use examples to demonstrate the desired writing style, tone, or persona.
*   **Reducing Ambiguity:** When a user's request is ambiguous, providing examples can help clarify your intent.

## How to Use Few-shot Examples

To use few-shot examples, you simply include them in the prompt you send to the model. The key is to structure the examples in a way that the model can easily understand the relationship between the input and the output.

### Example 1: Sentiment Analysis

Let's say we want to build a sentiment analysis tool. We can provide the model with a few examples of text and their corresponding sentiment:

```
Analyze the sentiment of the following sentences.

Sentence: "I love this new phone! It's so fast and the camera is amazing."
Sentiment: Positive

Sentence: "The movie was okay, but the ending was a bit disappointing."
Sentiment: Neutral

Sentence: "I had a terrible experience with their customer service."
Sentiment: Negative

Sentence: "This is the best pizza I've ever had!"
Sentiment:
```

By providing these examples, we're making it very clear to the model what we mean by "sentiment" and what the expected output values are.

### Example 2: Code Translation

We can also use few-shot examples to teach the model how to translate code from one programming language to another:

```
Translate the following Python code to JavaScript.

Python:
```python
def greet(name):
  print(f"Hello, {name}!")
```

JavaScript:
```javascript
function greet(name) {
  console.log(`Hello, ${name}!`);
}
```

Python:
```python
numbers = [1, 2, 3, 4, 5]
squared_numbers = [n**2 for n in numbers]
```

JavaScript:
```javascript
const numbers = [1, 2, 3, 4, 5];
const squaredNumbers = numbers.map(n => n * n);
```

Python:
```python
for i in range(5):
  print(i)
```

JavaScript:
```javascript
```

This teaches the model the specific syntax and idioms of the target language.

## Tips for Creating Effective Few-shot Examples

*   **Be Consistent:** Ensure that your examples are consistent in their structure and format.
*   **Cover a Variety of Cases:** Provide examples that cover the different scenarios and edge cases your application might encounter.
*   **Keep them Concise:** Use clear and concise examples that are easy for the model to understand.
*   **Quality over Quantity:** A few high-quality examples are often more effective than a large number of low-quality ones.

## A Powerful Tool for In-Context Learning

Few-shot examples are a powerful demonstration of "in-context learning," the ability of models to learn on the fly from the information provided in the prompt. By mastering this technique, you can build more sophisticated and adaptable MCP applications.

In the next chapter, we'll discuss "Response Shaping," which gives you even more control over the model's output.
