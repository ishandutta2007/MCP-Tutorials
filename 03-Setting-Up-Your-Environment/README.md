# Chapter 3: Setting Up Your Environment

Before you can start building Model-Centric Programming (MCP) applications, you need to set up your development environment. This chapter will guide you through the process of installing the necessary tools and libraries.

We'll be using Python for this course, as it's the most popular language for AI and machine learning development.

## Prerequisites

*   **Python 3.8 or higher:** If you don't already have Python installed, you can download it from the official [Python website](https://www.python.org/downloads/).
*   **A text editor or IDE:** We recommend using a modern code editor like [Visual Studio Code](https://code.visualstudio.com/), which has excellent support for Python development.

## 1. Create a Project Directory

First, create a new directory for your MCP projects. You can do this from your terminal or command prompt:

```bash
mkdir mcp-projects
cd mcp-projects
```

## 2. Set Up a Virtual Environment

It's a best practice to use a virtual environment for each of your Python projects. This isolates the project's dependencies from your global Python installation.

To create a virtual environment, run the following command in your project directory:

```bash
python -m venv .venv
```

This will create a new directory named `.venv` containing the virtual environment.

To activate the virtual environment, use the following command:

*   **On Windows:**

    ```bash
    .venv\Scripts\activate
    ```

*   **On macOS and Linux:**

    ```bash
    source .venv/bin/activate
    ```

When the virtual environment is active, you'll see its name in your terminal prompt (e.g., `(.venv) ...`).

## 3. Install a Library for making HTTP requests

Most of your interactions with AI models will happen over HTTP. For this, we'll install `requests`, a popular library for making HTTP requests.

```bash
pip install requests
```

This will be used in later chapters.

## 4. Obtain an API Key

To use a powerful, remotely-hosted AI model, you'll typically need an API key. This key authenticates your application and allows it to access the model's capabilities.

For this course, we'll assume you're using a hypothetical AI model service called "MCP AI". To get your API key, you would typically:

1.  Sign up for an account on the MCP AI website.
2.  Navigate to the API keys section of your account dashboard.
3.  Generate a new API key.

**Important:** Your API key is a secret! Do not share it publicly or commit it to version control.

## 5. Store Your API Key Securely

To use your API key in your code without exposing it, we recommend storing it as an environment variable.

*   **On Windows:**

    ```bash
    setx MCP_AI_API_KEY "your_api_key_here"
    ```

*   **On macOS and Linux:**

    ```bash
    export MCP_AI_API_KEY="your_api_key_here"
    ```

You'll need to restart your terminal or command prompt for the environment variable to take effect.

To access the API key in your Python code, you can use the `os` module:

```python
import os

api_key = os.getenv("MCP_AI_API_KEY")
```

## Your Environment is Ready!

You now have a complete development environment for building MCP applications. In the next chapter, you'll create your first MCP app.
