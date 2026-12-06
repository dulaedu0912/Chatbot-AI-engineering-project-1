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

# 6.Using a Wrapper to Interact with LLMs

## 1. API vs. SDK Wrapper

* **Direct HTTP API Calls:** In theory, you can interact with any LLM provider (like Groq or OpenAI) by manually constructing raw HTTP requests (`POST`), formatting JSON payloads, setting authorization headers, and parsing raw HTTP responses. However, doing this manually adds unnecessary boilerplate and complexity.
* **What is a Wrapper (SDK)?** A wrapper is an official or community-maintained Python library built on top of the provider's REST API. It abstracts away low-level HTTP networking details—allowing you to simply import a package, initialize a client instance with your API key, and call clean Python methods.
* **Provider Examples:** Groq provides its own official `groq` Python package, OpenAI provides `openai`, and orchestration frameworks like **LangChain** provide higher-level wrappers across multiple providers.

## 2. Why Use the OpenAI Wrapper Instead of the Groq Wrapper?

* **Industry Standard & Job Market Relevance:** The OpenAI Python SDK (`openai`) has become the *de facto* standard interface across the AI engineering industry. Most job postings, production codebases, and third-party tools expect familiarity with the OpenAI client structure.
* **OpenAI API Compatibility:** Because the OpenAI SDK format is so universal, many LLM providers—including **Groq**, local inference servers (like Ollama/LM Studio), and other cloud providers—design their endpoints to be **OpenAI-compatible**.
* **Provider Portability (Zero Vendor Lock-In):**
  * By using the `OpenAI` client class and overriding the `base_url` parameter to point to Groq (`https://api.groq.com/openai/v1`), your requests go directly to Groq's servers instead of OpenAI's.
  * If you later decide to switch providers (e.g., from Groq to OpenAI or a local model), you only need to swap the `base_url` and `api_key` without rewriting your application logic.

## 3. Next Step in the Course

* With the conceptual foundation complete (what LLMs are, how Groq works, and why the OpenAI wrapper is used), the tutorial moves directly into coding the first chatbot implementation in Python.

# 7.Building the Initial Chatbot Code

## 1. Installing Dependencies & Securing the API Key

* **Never Hardcode API Keys in Production:** While putting your API key directly in Python code works for quick experiments, pushing it to Git/GitHub exposes your credentials to anyone viewing the repository.
* **Environment Variables Setup:**
  1. Install `python-dotenv` alongside the `openai` SDK inside your virtual environment (`pipenv install openai python-dotenv`).
  2. Create a `.env` file in the root of your project folder (and ensure `.env` is listed in `.gitignore`).
  3. Store your Groq key inside `.env`:

```env
GROQ_API_KEY=your_groq_api_key_here
```

  4. Load and read the key in Python using `load_dotenv()` and `os.getenv()`:

```python
import os
from dotenv import load_dotenv

load_dotenv()
api_key = os.getenv("GROQ_API_KEY")
```

## 2. Initializing the OpenAI Client for Groq

* Import the `OpenAI` class from `openai` and instantiate a client object (named `llm` in the tutorial).
* Pass two critical arguments:
  * **`api_key`**: Your `GROQ_API_KEY` loaded from the environment.
  * **`base_url`**: `https://api.groq.com/openai/v1` — this redirects all OpenAI SDK calls to Groq's OpenAI-compatible servers instead of OpenAI's endpoints.

## 3. Making the Chat Completion Request

Inside the `bot(message)` function, the instructor calls `llm.chat.completions.create(...)`:

* **`llm.chat.completions.create()`:**
  * `.chat` specifies conversational interaction (as opposed to embeddings or image generation).
  * `.completions.create()` sends the prompt to generate a text completion.
* **Key Arguments Passed:**
  1. **`model`**: The model identifier copied from the Groq console (e.g., `"llama-3.1-8b-instant"` or similar Groq-hosted model).
  2. **`messages`**: A Python `list` of message dictionaries. Each dictionary requires two keys:
     * `"role"`: Set to `"user"` (other valid roles are `"system"` for behavior instructions and `"assistant"` for past model replies).
     * `"content"`: The actual text string (`message`) passed into the `bot()` function.

## 4. Extracting & Returning the Model's Response

* The API returns a structured completion object containing metadata (ID, token usage, model info) and a `choices` list.
* By default, the API generates **1** candidate response, located at `response.choices[0]`.
* Inside `choices[0]`, there is a `message` object (with `role="assistant"` and `content="..."`).
* To extract only the generated text string:

```python
return response.choices[0].message.content
```

## 5. Complete Initial Code Structure

Putting all the pieces from this section together:

```python
import os
from dotenv import load_dotenv
from openai import OpenAI

# 1. Load environment variables from .env
load_dotenv()

# 2. Initialize OpenAI client pointed at Groq
llm = OpenAI(
    api_key=os.getenv("GROQ_API_KEY"),
    base_url="https://api.groq.com/openai/v1"
)

# 3. Define the bot function
def bot(message):
    response = llm.chat.completions.create(
        model="llama-3.1-8b-instant",
        messages=[
            {"role": "user", "content": message}
        ]
    )
    return response.choices[0].message.content

# 4. Run a single interaction
def main():
    user_input = input("Ask something: ")
    reply = bot(user_input)
    print(reply)

main()
```

# 8.LLM Parameters

## 1. Message Roles (`role` parameter)

Every message object passed inside the `messages` list has a `role` defining who is speaking and how the model should treat the text:

* **`"system"`:** Sets high-level instructions, persona, tone, or behavioral rules for the model (e.g., *"You are a helpful coding assistant"*).
* **`"user"`:** Represents the prompt or query coming from the human user.
* **`"assistant"`:** Represents previous responses generated by the LLM itself.

## 2. Controlling Creativity vs. Determinism (`temperature` & `top_p`)

Both parameters control randomness in token selection, though in practice you adjust **`temperature`** and leave **`top_p`** at its default (`1`).

* **`temperature` (Range: `0.0` to `2.0`):**
  * **Low Temperature (`0.0 – 0.3`):** Makes the model **deterministic, predictable, and focused**. Given the same input multiple times, it will produce nearly identical answers.
    * *Best for:* Coding tasks, factual Q&A, math, and structured data extraction where reliability and consistency matter.
  * **High Temperature (`0.8 – 2.0`):** Increases randomness, making outputs more **varied, diverse, and creative**.
    * *Best for:* Creative writing, storytelling, and brainstorming.
* **`top_p` (Nucleus Sampling):** An alternative way to control randomness by restricting token choices to a cumulative probability mass. The instructor notes that you almost always tune `temperature` instead of changing both simultaneously.

## 3. Controlling Output Length (`max_tokens` / `max_completion_tokens`)

* **Purpose:** Sets a hard ceiling on the maximum number of tokens the model is allowed to generate in a single response—useful for preventing runaway responses and controlling API costs.
* **Important Caveat (Hard Cutoff):** `max_tokens` does **not** tell the model to write a shorter, complete summary. Instead, it acts like a hard stop: once the model hits that exact token count, generation abruptly cuts off mid-sentence. (To get concise answers, instruct the model via the prompt rather than relying solely on `max_tokens`).

## 4. Additional Request Parameters Shown in the Code Snippet

In the Groq code snippet displayed during this section (`model="openai/gpt-oss-20b"`), the instructor also highlights standard request parameters seen in Groq's playground exports:

* **`stream` (`True` / `False`):** Determines whether the response is sent back incrementally token-by-token in real time (`True`) or returned all at once after generation finishes (`False`).
* **`stop` (`None` or string/list):** Specifies custom stop sequences that immediately halt text generation if the model outputs them.
* **`reasoning_effort` (`"low"` / `"medium"` / `"high"`):** Available on reasoning-capable models to control how much internal thinking/compute the model spends before answering.

# 9.Adding a Conversation Loop

## 1. Purpose of Refactoring into a `chat()` Function

* Previously, the single-turn prompt logic lived directly inside `main()`.
* To keep the code clean and modular, the instructor extracts the loop logic into a dedicated `chat()` function and calls `chat()` inside `main()`.

## 2. Exact Code Shown on Screen

```python
def chat():
    while True:
        user_input = input(
            'Ask something: (type "q" to terminate): ').strip().lower()

        if user_input == 'q':
            print('Good luck')
            break

        bot_answer = bot(user_input)
        print(bot_answer)


def main():
    chat()


if __name__ == '__main__':
    main()
```

## 3. Step-by-Step Breakdown of How It Works

1. **Infinite Loop (`while True:`):** Keeps the program running continuously so the user can send multiple messages without restarting the script.
2. **Reading & Normalizing Input:**
   * `input('Ask something: (type "q" to terminate): ')` prompts the user in the terminal.
   * `.strip()` removes accidental leading or trailing whitespace.
   * `.lower()` converts the input to lowercase so typing either `'q'` or `'Q'` matches the exit check cleanly.
3. **Exit Condition (`if user_input == 'q':`):**
   * Prints `'Good luck'` and executes `break` to exit the `while True` loop and terminate the program cleanly.
4. **Calling the Bot & Printing Output:**
   * Passes `user_input` to `bot(user_input)`, stores the returned string in `bot_answer`, and prints it.
5. **Transition to Conversation History:**
   * After testing the loop with `"hello"`, the instructor points out the next critical limitation: although the user can now ask multiple questions in a row, the chatbot still has no memory between turns—which leads directly into implementing **Conversation History**.

# 10.Conversation History

## 1. The Follow-Up Question Problem

* **Slide Title:** `AN EXAMPLE` — **Follow-up Questions** (with **Chatbot** header).
* **Example Exchange Shown on Screen:**
  * **User:** *"What is the capital of France?"*
  * **Assistant:** *"The capital of France is Paris."*
  * **User:** *"What is its population?"*
  * **Assistant:** *"Sorry, I'm not sure what 'its' refers to."*
* **Key Takeaway on Screen:** *"The model sees only the last question"* (with caption/subtitle: *"That's the whole point of what I'm going to talk about."*).
* **Why This Happens:** Without conversation history sent along with the new prompt, the model only receives the latest follow-up message (`"What is its population?"`) and lacks context from earlier turns (`"What is the capital of France?"` / `"Paris"`).

