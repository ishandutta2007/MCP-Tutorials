# Chapter 4: Your First MCP App

Now that your environment is set up, it's time to build your first Model-Centric Programming (MCP) application. We'll start with a simple "hello world" style example to illustrate the basic workflow.

Our goal is to create an application that can generate a friendly greeting in a specified language.

## 1. The Concept

Our application will take a language name (e.g., "French") as input and use an AI model to generate a "hello" message in that language.

This simple example will introduce you to the core components of an MCP application:

*   **Schema:** Defining the inputs and outputs.
*   **Prompt:** Instructing the model what to do.
*   **Model Call:** Sending the request to the model and getting the response.

## 2. The Code

Create a new Python file named `greeter.py` in your project directory and add the following code:

```python
import os
import requests
import json

# Get the API key from the environment variable
api_key = os.getenv("MCP_AI_API_KEY")
if not api_key:
    raise ValueError("API key not found. Please set the MCP_AI_API_KEY environment variable.")

# Define the API endpoint for our hypothetical MCP AI service
api_url = "https://api.mcp-ai.com/v1/generate"

def generate_greeting(language: str) -> str:
    """
    Generates a greeting in the specified language using the MCP AI model.
    """

    # 1. Define the Schema (as a Python dictionary)
    # This describes the expected input and output of the model for this task.
    schema = {
        "input": {
            "language": "The language to generate the greeting in."
        },
        "output": {
            "greeting": "The generated greeting message."
        }
    }

    # 2. Create the Prompt
    # This is the instruction we'll give to the model.
    # We're using an f-string to insert the desired language into the prompt.
    prompt = f"Generate a simple 'hello' greeting in {language}."

    # 3. Prepare the Request
    # We'll send the schema, prompt, and input data to the model.
    request_data = {
        "schema": schema,
        "prompt": prompt,
        "input": {
            "language": language
        }
    }

    # Set the authorization headers
    headers = {
        "Authorization": f"Bearer {api_key}",
        "Content-Type": "application/json"
    }

    # 4. Make the API Call
    try:
        response = requests.post(api_url, headers=headers, data=json.dumps(request_data))
        response.raise_for_status()  # Raise an exception for bad status codes

        # 5. Process the Response
        response_data = response.json()
        greeting = response_data.get("output", {}).get("greeting")

        if not greeting:
            return "Sorry, I couldn't generate a greeting for that language."

        return greeting

    except requests.exceptions.RequestException as e:
        return f"An error occurred: {e}"

# 6. Run the Application
if __name__ == "__main__":
    target_language = "Spanish"
    message = generate_greeting(target_language)
    print(f"The greeting in {target_language} is: {message}")

    target_language = "Japanese"
    message = generate_greeting(target_language)
    print(f"The greeting in {target_language} is: {message}")
```

## 3. Running the Application

Save the `greeter.py` file and run it from your terminal (make sure your virtual environment is still active):

```bash
python greeter.py
```

## 4. Understanding the Code

Let's break down what's happening in the `greeter.py` script:

1.  **Schema Definition:** We created a Python dictionary to represent the schema. This tells the model that it should expect an input with a `language` field and that it should produce an output with a `greeting` field.
2.  **Prompt Creation:** We constructed a simple prompt that clearly instructs the model on what to do.
3.  **API Request:** We packaged the schema, prompt, and input data into a JSON object and sent it to the model's API endpoint using a POST request.
4.  **Authorization:** We included our API key in the `Authorization` header to authenticate the request.
5.  **Response Handling:** We parsed the JSON response from the API, extracted the generated greeting, and handled potential errors.
6.  **Main Execution Block:** The `if __name__ == "__main__":` block allows us to run the `generate_greeting` function with some example inputs when the script is executed directly.

## Congratulations!

You've just built and run your first MCP application. While this is a simple example, it demonstrates the fundamental principles of defining a task, instructing a model, and processing its output.

In the next chapter, we'll dive much deeper into the concept of schema definition, which is one of the most important aspects of MCP.
