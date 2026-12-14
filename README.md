What is Ollama? How to Install and configure It Locally?
   Ollama is a tool that allows you to download, run, and interact with LLMs directly on your computer.
 For Ex: We can run AI models locally without needing an OpenAI Api key.
 
For learning LLMs, RAG, Python, and Java Spring Boot, Ollama is good starting point for developing AI applications.

What is Ollama?

Normally, when developing an AI applications using OpenAI, our application sends requests to OpenAIs servers.
With Ollama, you can run AI model locally.

Architecture:

Using OPenAI: 
JAVA/PYTHON Application -> OPenAI API -> OpenAI Model -> Response

Using Ollama:

Java/Python Application -> Ollama Local API -> Local LLM -> Response

Step-By-Step Ollama Installation On windows

Step 1: Download Ollama
Visit the official website : https://ollama.com/download/windows

Click the Download for Windows

Ollama supports Windows 10 version 22H@ or newer.

Step 2: 
1. Download the installer.
2. Double-click OllamaSetup.exe
3. Follow the installation instructions
4. Wait for installation complete

Note: Ollama will run in the background after installation.

Execute in BAT(CMD prompt) or Git Bash
ollama --version

Step 3: Download First LLM
 in CMD prompt or Git Bash
 ollama pull llama3.2

Step 4: Run the Model (Go to https://ollama.com/library/gemma check Models section.  Take any one model based on your system configuration)
 ollama run gemma:2b

Step 5: Start Ollama as an API server

Ollama exposes its local API at:  http://localhost:11434



