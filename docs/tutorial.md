# 1.Setting Up the Development Environment

## 1. Installing Core Software

* **Code Editor (VS Code):** Download and install Visual Studio Code from `code.visualstudio.com` matching your operating system.
* **Python Interpreter:** Download and install Python from `python.org`.
* **Verify Installation:** Open your terminal and run `python3` (on macOS/Linux) or `python` (on Windows) to confirm Python is installed and working properly.

## 2. Creating the Project Folder & Initial File

1. Create a new project folder on your machine (e.g., `ai_engineering`).
2. Open your terminal inside that folder and launch VS Code:

```bash
code .
```

*(Alternatively, open VS Code and go to **File > Open Folder**.)*

3. Inside the project folder, create your first Python file named `chatbot.py`.

## 3. Configuring VS Code Extensions & Tools

Open the **Extensions** panel in VS Code to set it up as a full Python IDE:

* **Python Extension (by Microsoft):** Install the official Microsoft Python extension for language support and debugging.
* **Linter (`pylint`):** The Python extension uses `pylint` to catch code issues. Open the VS Code integrated terminal (`` Ctrl + ` ``) and install/update it:

**macOS / Linux:**

```bash
python3 -m pip install -U pylint
```

**Windows:**

```bash
python -m pip install -U pylint
```

* **Code Formatter (`autopep8`):** Install the `autopep8` extension/formatter so your code automatically follows PEP 8 styling standards.
* **Enable Format on Save:** Instead of manually formatting every time (`Cmd/Ctrl + Shift + P` → *Format Document*), enable automatic formatting:
  1. Go to **Code / File > Preferences > Settings**.
  2. Search for `format on save` and check **Editor: Format On Save**.

## 4. Setting Up the Virtual Environment & Code Runner

To isolate project dependencies and run scripts cleanly inside VS Code:

1. Create a Python virtual environment inside your project directory and copy/note its interpreter path.
2. **Configure Code Runner:** If you use the **Code Runner** extension to execute scripts, it needs the exact path to your virtual environment's Python interpreter so it does not default to the global system Python:
   * Open **Preferences > Settings**.
   * Switch to the **Workspace** tab (so the configuration applies only to this project, not globally).
   * Click the **Open Settings (JSON)** icon in the top-right corner.
   * Search for `executorMap` (`code-runner.executorMap`) and update the `"python"` entry to point directly to your virtual environment's Python executable path.

# 2.Building the Chat Function

## 1. Setting Up the Program Entry Point

* In `chatbot.py`, start by defining a `main()` function (initially using the `pass` keyword as a placeholder so Python does not raise an indentation/empty-block syntax error).
* Use Python's standard entry-point guard (`if __name__ == "__main__":`) to ensure `main()` runs only when `chatbot.py` is executed directly (and not when imported as a module into another file):

```python
if __name__ == "__main__":
    main()
```

## 2. Capturing User Input

* Inside `main()`, prompt the user for a query using Python's built-in `input()` function with the label `"Ask something: "` and store their text in a variable named `user_input`.

## 3. Defining the `bot()` Function

* Create a dedicated function `def bot(message):` that will hold the chatbot's core logic (and will later be connected to a real LLM).
* **Parameter (`message`):** Represents the user's question/query passed to the bot.
* **Placeholder Response:** To keep the initial skeleton simple before adding LLM API calls, ignore `message` for now and return a hardcoded string stored in `answer` (`"Hello, how can I help you?"`):

```python
def bot(message):
    answer = "Hello, how can I help you?"
    return answer
```

## 4. Wiring `bot()` into `main()`

* Inside `main()`, call `bot(user_input)`, save the returned string in a variable called `bot_answer`, and print it to the console:

```python
def bot(message):
    answer = "Hello, how can I help you?"
    return answer


def main():
    user_input = input("Ask something: ")
    bot_answer = bot(user_input)
    print(bot_answer)


if __name__ == "__main__":
    main()
```

# 3.What is an LLM

## 1. From Using Chatbots to AI Engineering

* **End-User Workflow vs. Programmatic Workflow:** Normally, as a user of tools like ChatGPT or Claude, you type a question into a web interface and read the answer directly.
* **Programmatic Integration:** Instead of interacting through a chat UI, you write a program that sends user queries to an LLM and receives responses back inside your code.
* **AI Engineering vs. Model Building:**
  * Rather than training or building machine learning models from scratch, **AI Engineers** work with **pre-trained models**.
  * The core focus of AI engineering is integrating these existing models into real-world products and applications to add AI-powered features.

## 2. How an LLM Generates Text

* **Token-by-Token Generation:** Under the hood, a Large Language Model (LLM) generates text sequentially—one **token** at a time—predicting what comes next based on the input prompt and the tokens generated so far.
* **Completion Token (Stop Signal):** The model continues generating tokens until it produces a special **completion token**, which signals that the response is finished and returns the final output.

## 3. Well-Known Large Language Models

The instructor highlights several major LLMs and their creators that you will encounter in AI engineering:

* **ChatGPT / GPT models** — OpenAI
* **Claude** — Anthropic
* **Gemini** — Google
* **Llama** — Meta
* **Mistral** — Mistral AI
* **DeepSeek** — DeepSeek

# 4.Exploring Hugging Face & Open-Source vs. Proprietary Models

## 1. Navigating the Hugging Face Models Hub

* **What is Hugging Face?** A central platform where you can discover, inspect, and experiment with pre-trained AI models without needing your own local hardware.
* **Models Section:** Browse published models, search by name, and narrow results using filters (such as libraries like **PyTorch**, **TensorFlow**, and Hugging Face's own **Transformers** library, as well as inference providers).
* **Model Variations & Versions:** Popular open-source model families (such as Meta's **Llama**) appear in multiple variations—often sharing the same underlying architecture but differing in parameter count or fine-tuning.

## 2. Understanding Model Cards & Hosted Inference

* **Model Identifier:** Each model has a unique identifier string (with a one-click copy icon) used to load or reference the model in code.
* **Model Card (Documentation):** The main page of a model acts as its technical documentation, detailing:
  * What the model is and who published it.
  * How it was trained and which datasets were used.
  * Evaluation **benchmarks** to help you decide whether the model fits your use case.
* **In-Browser Testing:** Many model pages include an interactive widget allowing you to enter prompts and test responses directly in your browser without downloading the model to your computer or server.
* **"Use this model" Button:** Provides starter code snippets and notebooks showing how to load or call the model across different libraries and providers—making it beginner-friendly.

## 3. Closed-Source vs. Open-Source Models

* **Closed-Source (Proprietary) Models:** Models created by companies like OpenAI or Anthropic are accessible only through the APIs provided by those companies themselves.
* **Open-Source Models:** When you find an open-source model on Hugging Face, you have **two ways** to use it:
  1. **Self-Hosting (Local/Server):** Download and run the model directly on your own hardware.
  2. **Inference Providers (APIs):** Use a third-party provider that has already deployed the model on their own optimized hardware and exposes access through an API (which is the approach used next with **Groq**).

# 5.Using the Groq Provider

## 1. Why Use Groq?

* **Generous Free Tier:** Groq offers a free tier with high enough rate limits for learning, experimentation, and building all the projects in the course without spending money.
* **Reasonable Production Pricing:** If you scale to a paid plan for real-world production applications, the pricing remains very affordable.
* **Wide Model Selection:** It hosts a variety of pre-trained open-source models (such as Llama, Mistral, etc.) suited for different tasks (text generation, reasoning, etc.).
* **Ultra-Fast Inference Speed:** Groq uses specialized custom hardware (**LPUs — Language Processing Units**) and optimized infrastructure designed specifically for running LLMs, resulting in near-instant token generation and extremely low latency.

## 2. Navigating the Groq Console (`console.groq.com`)

* **API Keys Dashboard:** Where you generate and manage secret API keys to authenticate requests from your Python application.
* **Models & Limits Overview:**
  * In the Groq dashboard/documentation, you can browse all available hosted models along with their **Context Window** sizes.
  * **Checking Free Tier Rate Limits:** Hovering over or inspecting individual models shows exact free-tier quotas, including:
    * **RPM / RPD:** Requests per minute and requests per day.
    * **TPM / TPD:** Tokens per minute and tokens per day.

## 3. Setup Action Items & How It Connects to Code

1. **Create an Account:** Sign up on the Groq Cloud console (`console.groq.com`).
2. **Generate an API Key:** Create a new API key and save it securely for use in your project environment.
3. **OpenAI SDK Compatibility:** Instead of locking your code into Groq's proprietary Python SDK, the course uses the standard **OpenAI Python wrapper** (`openai`) pointed at Groq's OpenAI-compatible endpoint:

```python
base_url="https://api.groq.com/openai/v1"
```

This pattern makes it easy to swap between Groq, OpenAI, or local providers later just by changing the `base_url` and `api_key`.
