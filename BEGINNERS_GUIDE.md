<!--
File: BEGINNERS_GUIDE.md
Purpose: Comprehensive, beginner-friendly documentation for setting up, configuring, using, and integrating the Augment AI workbench.
Sections:
  1. Introduction & Overview
  2. Prerequisites
  3. Installation
  4. Configuration & Connections
  5. Usage Guide
  6. Integration (CLI, VSCode, API)
  7. Under the Hood (Core Concepts)
-->

# The Absolute Beginner's Guide to Augment

Welcome to **Augment**! If you are completely new to AI, programming, or running local AI tools, you are in the right place. This guide will hold your hand from start to finish, explaining every single step in plain English so you can get Augment running on your machine and integrate it into your workflow.

---

## 📑 Table of Contents

1. [What is Augment?](#1-what-is-augment)
2. [Prerequisites: What You Need Before You Start](#2-prerequisites-what-you-need-before-you-start)
3. [Step-by-Step Installation](#3-step-by-step-installation)
4. [Configuration & Connections](#4-configuration--connections)
5. [How to Use Augment](#5-how-to-use-augment)
6. [Integrating Augment with Other Programs](#6-integrating-augment-with-other-programs)
7. [Core Concepts: How It Thinks](#7-core-concepts-how-it-thinks)

---

<!-- Section -->
## 1. What is Augment?

**Augment** is your personal, local AI assistant that lives on your computer.

Think of it like ChatGPT, but with superpowers for your computer files. It doesn't just talk to you; it can actually read your files, edit your code, remember things across multiple conversations, and use "tools" to search the web or run commands.

Because it runs on your computer, you have total control over it. There are no monthly subscriptions (unless you choose to pay for a specific AI provider), no hidden dashboards, and you can point it to use almost any AI model you want (like OpenAI, Groq, or even entirely free local models running on your own hardware).

---

<!-- Section -->
## 2. Prerequisites: What You Need Before You Start

Before we can use Augment, your computer needs a few basic programs installed. If you don't have these, don't worry, they are free and easy to get.

### 1. Python (Version 3.11 or newer)
Python is the programming language that Augment is built with. Your computer needs it to understand Augment's code.
- **Windows**: Go to [Python.org](https://www.python.org/downloads/) and download the latest version. **Crucial:** When running the installer, make sure to check the box that says **"Add python.exe to PATH"** before you click Install.
- **Mac**: Mac usually comes with Python, but it might be old. Go to [Python.org](https://www.python.org/downloads/) or use a tool like Homebrew (`brew install python`).
- **Linux**: Use your package manager (e.g., `sudo apt install python3 python3-venv`).

### 2. Git
Git is a tool that lets you download ("clone") code from GitHub.
- Download and install Git from [git-scm.com](https://git-scm.com/).

### 3. A Modern Web Browser
Chrome, Firefox, Edge, Safari, or Brave. Augment has a built-in user interface that runs inside your web browser.

---

<!-- Section -->
## 3. Step-by-Step Installation

Now that you have Python and Git, let's install Augment! Open your **Terminal** (Mac/Linux) or **Command Prompt / PowerShell** (Windows).

### Step A: Download the Code
Type the following command and press Enter. This downloads Augment to a folder on your computer.
```bash
git clone https://github.com/your-org/augment.git
```
Then, move inside that new folder:
```bash
cd augment
```

### Step B: Create a Virtual Environment
A "virtual environment" is like a clean, isolated room for Augment to play in, so its files don't mess up anything else on your computer.

Run this to create the room (named `.venv`):
```bash
python -m venv .venv
```

Now, "enter" the room (activate it):
- **Windows PowerShell**: `.\.venv\Scripts\Activate.ps1`
- **Windows Command Prompt**: `.\.venv\Scripts\activate.bat`
- **Mac/Linux**: `source .venv/bin/activate`
*(You will know it worked if you see `(.venv)` at the beginning of your command line prompt).*

### Step C: Install the Software
Now we tell Python to install all the puzzle pieces Augment needs to function.
```bash
python -m pip install -e ".[all,dev]"
```
*(This might take a minute or two as it downloads dependencies from the internet).*

If you plan on letting Augment browse websites visually (highly recommended), run this command too:
```bash
python -m playwright install chromium
```

---

<!-- Section -->
## 4. Configuration & Connections

Augment needs an AI "brain" to work. We have to tell it where to find this brain, which is called a **Provider**.

### Creating your Config File
In your `augment` folder, there is an example configuration file. You need to make a copy of it to create your real one.

- **Windows**: `copy config.example.yaml config.yaml`
- **Mac/Linux**: `cp config.example.yaml config.yaml`

### Getting an API Key (Connecting to the AI Brain)
By default, the `config.yaml` file is set up to use **Groq** (a very fast AI provider). You can also use **OpenAI** (ChatGPT's creator).

1. Go to [Groq Console](https://console.groq.com/) or [OpenAI Platform](https://platform.openai.com/).
2. Create an account.
3. Find the "API Keys" section and generate a new secret key. It will look like a long string of random letters and numbers. **Copy this key.**

### Setting the Key on your Computer
You need to tell your computer to hold onto this key so Augment can use it.
- **Windows PowerShell**: `$env:AUGMENT_API_KEY = "your-api-key"`
- **Mac/Linux**: `export AUGMENT_API_KEY="your-api-key"`

*(Replace `your-api-key` with the actual key you copied).*

### Changing Models (Optional)
If you open `config.yaml` in any text editor (like Notepad), you will see a section like this:
```yaml
provider:
  id: default
  name: OpenAI Compatible
  endpoint: https://api.groq.com/openai/v1
  api_key_env: AUGMENT_API_KEY
  model: llama-3.1-8b-instant
```
- If you are using Groq, keep the endpoint as is.
- If you are using OpenAI, change the endpoint to `https://api.openai.com/v1` and change the model to `gpt-4o`.
- **Local offline models:** If you have LM Studio or Ollama running locally, change the endpoint to `http://127.0.0.1:1234/v1` (LM Studio) or `http://127.0.0.1:11434/v1` (Ollama), and you don't even need an API key!

---

<!-- Section -->
## 5. How to Use Augment

There are two main ways to use Augment: the visual Web UI, and the text-based Command Line (CLI).

### The Web UI (Recommended)
To launch the beautiful chat interface, type:
```bash
augment serve --host 127.0.0.1 --port 8787
```
*(On Windows, you can also just double-click the `start.bat` file in the folder!)*

Now, open your web browser and go to:
**`http://127.0.0.1:8787`**

You will see a chat box! Try saying: *"Hello, what files are in this folder?"* You will watch the AI stream its thoughts, plan its actions, and read your computer's files.

### The Command Line Interface (CLI)
If you just want a quick answer without opening a browser, make sure you are in your activated `.venv` terminal and type:
```bash
augment chat "Summarize the README.md file in one sentence."
```
Augment will print the answer directly in your terminal.

---

<!-- Section -->
## 6. Integrating Augment with Other Programs

Augment is incredibly flexible. Here is how you can use it alongside the other tools you work with.

### A. Integrating into your Terminal/Scripts (CLI Scripts)
Because you can run `augment chat`, you can build this into other scripts (like Bash or PowerShell).
For example, if you write a bash script to test your code, and the test fails, you can automatically send the error to Augment:

```bash
# Example inside a script.sh file:
test_output=$(run_my_tests 2>&1)
if [ $? -ne 0 ]; then
  augment chat "My tests failed with this output: $test_output. How do I fix this?"
fi
```
This turns Augment into an automated sidekick for your daily scripting tasks.

### B. Using Augment on Other Projects (e.g., VSCode)
By default, Augment looks at the folder it is installed in. But what if you are building a website in a totally different folder, like `C:\Users\You\Documents\MyWebsite`, and you are editing it in VSCode?

You can tell Augment to change its "Workspace Root". Open your `config.yaml` file in the Augment folder, and look for this line:
```yaml
workspace_root: .
```
Change `.` to the path of your other project:
```yaml
workspace_root: C:\Users\You\Documents\MyWebsite
```
Now, when you use Augment, it will have access to read and edit the files for your website! You can leave Augment open on one monitor, and VSCode open on the other, asking Augment to write code for your VSCode project.

### C. Connecting as an API from Other Apps
Augment runs on a backend web server called FastAPI. This means other applications can talk directly to Augment over the network.

When you run `augment serve` or double-click `start.bat`, it starts an HTTP server at `http://127.0.0.1:8787`.

If you are building your own Python program, React app, or Node.js tool, you can send data to Augment by making standard HTTP POST requests.
For example, you can send a POST request to `/api/chat` with your message, and Augment will return the response. Or you can connect via **Server-Sent Events (SSE)** at `/api/chat/stream` to get a live, word-by-word streaming response directly into your custom application. This essentially lets you build Augment's brain into *any* software you are creating.

---

<!-- Section -->
## 7. Core Concepts: How It Thinks

To get the most out of Augment, it helps to understand how it differs from a normal chatbot.

1. **ReAct Loop:** When you ask Augment to do something complex, it doesn't just guess the answer immediately. It uses a system called "ReAct" (Reasoning and Acting). First, it **thinks** about the problem. Then it **acts** by using a tool (like reading a file). Then it **observes** the result. It repeats this loop until the task is done.
2. **Tools:** Augment has specific "tools" it is allowed to use. It can read files, write files, search the web, and run terminal commands. You can see a list of what it can do by typing `augment tools` in your terminal.
3. **Memory:** Unlike standard ChatGPT which forgets everything when you close the tab, Augment saves its memory to your hard drive. If you teach it something today, it can remember it tomorrow.
4. **Rules & Contracts:** You can create files called `.augment/RULES.md` or `AGENTS.md` in your project folder. Augment will read these before it does anything, ensuring it always writes code exactly the way you want it to.

---
*Happy building! You now have a powerful AI assistant running locally on your machine.*
