# Setting Up the Development Environment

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
