# NVIDIA Chatbot 🤖

A simple command-line chatbot built using **LangChain** and **NVIDIA NIM (nemotron-3-nano)** model, with full conversation history maintained across the session.

## ✨ Features

- Real-time chat with an NVIDIA-hosted LLM (`nvidia/nemotron-3-nano-30b-a3b`)
- Maintains complete chat history (System, Human, and AI messages) for context-aware responses
- Simple CLI interface — type `exit` anytime to end the conversation
- API key securely loaded via environment variables (`.env`)

## 🛠️ Tech Stack

- **Python**
- **LangChain** (`langchain-nvidia-ai-endpoints`, `langchain-core`)
- **NVIDIA NIM API** (nemotron-3-nano model)
- **python-dotenv** for environment variable management
- **Jupyter Notebook**

## 📂 Project Structure

```
nvidia_chatbot/
├── nvidia_chatbot.ipynb   # Main notebook with chatbot code
├── .env.example           # Sample env file (no real keys)
├── .gitignore
└── README.md
```

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/nvidia_chatbot.git
cd nvidia_chatbot
```

### 2. Install dependencies

```bash
pip install langchain-nvidia-ai-endpoints langchain-core python-dotenv
```

### 3. Set up your environment variables

Copy `.env.example` to `.env` and add your NVIDIA API key:

```bash
cp .env.example .env
```

```
NVIDIA_API=your_actual_nvidia_api_key_here
```

Get your API key from [NVIDIA NIM / build.nvidia.com](https://build.nvidia.com/).

### 4. Run the notebook

```bash
jupyter notebook nvidia_chatbot.ipynb
```

Run all cells and start chatting in the input prompt. Type `exit` to stop.

## 💬 Example

```
you : hello sir
AI  : Hello! How can I assist you today?
```

## 📌 How It Works

1. Loads the NVIDIA API key from `.env` using `python-dotenv`
2. Initializes `ChatNVIDIA` with the `nemotron-3-nano` model
3. Starts a loop that takes user input, appends it to `chat_history`
4. Sends the full history to the model for context-aware replies
5. Appends the AI's response back to `chat_history` and prints it

## 🔒 Security Note

Your `.env` file (containing your real API key) is **not** committed to this repo — it's excluded via `.gitignore`. Only `.env.example` (with placeholder values) is tracked.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
