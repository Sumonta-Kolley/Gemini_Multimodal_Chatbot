<div align="center">

# 🤖 Gemini Multimodal Chatbot

### Chat with Google Gemini using text, or upload an image and ask questions about it.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Chat%20UI-FF4B4B?logo=streamlit&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini-4285F4?logo=googlegemini&logoColor=white)
![Multimodal](https://img.shields.io/badge/Input-Text%20%2B%20Image-8A2BE2)

</div>

---

## 📑 Table of Contents

- [✨ Features](#-features)
- [🧭 How It Works](#-how-it-works)
- [🧰 Tech Stack](#-tech-stack)
- [📂 Project Structure](#-project-structure)
- [🚀 Getting Started (Step by Step)](#-getting-started-step-by-step)
- [🖥️ Using the App](#️-using-the-app)
- [💬 Example Prompts](#-example-prompts)
- [⚙️ Customising the Bot](#️-customising-the-bot)
- [🧪 Quick Command-Line Test](#-quick-command-line-test)
- [🧯 Troubleshooting](#-troubleshooting)
- [⚠️ Limitations](#️-limitations)
- [🗺️ Ideas for Improvement](#️-ideas-for-improvement)
- [📄 License](#-license)

---

## ✨ Features

| | Feature | Description |
|---|---|---|
| 💬 | **Text chat** | Ask anything and get clear, beginner-friendly answers. |
| 🖼️ | **Image understanding** | Upload a PNG, JPG, JPEG or WebP image and ask about it. |
| 🧠 | **Conversation memory** | Earlier messages are sent with each request, so follow-up questions make sense. |
| 🧹 | **Clear button** | Wipe the conversation from the sidebar with one click. |
| 🛡️ | **Honest answers** | The assistant is instructed to describe only what it can reasonably see and to explain uncertainty. |
| 🧱 | **Clean error handling** | Missing API key, empty messages and API failures show friendly messages instead of crashing. |

---

## 🧭 How It Works

```mermaid
flowchart LR
    U["👤 You<br/>text + optional image"] --> A["app.py<br/>Streamlit chat UI"]
    A --> B["gemini_bot.py<br/>get_gemini_response()"]
    B --> C["Build conversation<br/>history + new prompt"]
    C --> D["Attach image<br/>(converted to JPEG)"]
    D --> E["☁️ Gemini API<br/>gemini-flash-lite-latest"]
    E --> B
    B --> A
    A --> U
```

1. You type a message and, optionally, upload an image.
2. `app.py` collects the earlier messages as history and calls `get_gemini_response()`.
3. `gemini_bot.py` converts the history into Gemini's format, adds your new prompt, and attaches the image (as JPEG) to the latest message.
4. The request goes to the Gemini API with a system instruction and settings (`temperature=0.7`, up to 2,048 output tokens).
5. The reply is shown in the chat.

---

## 🧰 Tech Stack

| Tool | Used for |
|---|---|
| **Python** | Application logic |
| **Streamlit** | Chat interface, file uploader and sidebar |
| **google-genai** | Official Google Gen AI SDK for calling Gemini |
| **python-dotenv** | Loading the API key from a `.env` file |
| **Pillow (PIL)** | Opening and converting uploaded images |

---

## 📂 Project Structure

```text
gemini-multimodal-chatbot/
├── app.py               # 🖥️ Streamlit chat interface
├── gemini_bot.py        # 🤖 Gemini client, conversation builder and response function
├── requirements.txt     # 📋 Dependencies
├── .env                 # 🔑 Your API key (create this yourself, never upload it)
├── .gitignore           # 🚫 Keeps .env and other private files out of GitHub
└── README.md
```

> 💡 The Streamlit file must be named `app.py` to match the run command below. If your copy has a different name, rename it, or use your file name in the command. `gemini_bot.py` must keep its name because `app.py` imports it.

---

## 🚀 Getting Started (Step by Step)

### ✅ Prerequisites

- **Python 3.10 or newer**
- **pip**
- A free **Gemini API key** from [Google AI Studio](https://aistudio.google.com/app/apikey)

---

### Step 1 · Get the project

```bash
git clone <your-repository-url>
cd gemini-multimodal-chatbot
```

Or download the ZIP and extract it.

---

### Step 2 · Create a virtual environment

**Windows (PowerShell)**

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

✅ You should see `(.venv)` at the start of your prompt.

---

### Step 3 · Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

---

### Step 4 · Add your API key 🔑

Create a file named **`.env`** in the project folder (next to `app.py`) with this one line:

```env
GEMINI_API_KEY=your_api_key_here
```

- No quotes and no spaces around `=`.
- The file name starts with a dot and has no other extension (not `.env.txt`).

> 🔒 **Never upload `.env` to GitHub.** Add it to `.gitignore` (see the Troubleshooting section) before your first commit.

---

### Step 5 · Launch the app 🚀

```bash
streamlit run app.py
```

Open the URL Streamlit prints (usually **http://localhost:8501**).

> If `streamlit` isn't found, use `python -m streamlit run app.py`.

---

## 🖥️ Using the App

### 💬 Text chat

1. Type a message in the box at the bottom.
2. Press Enter and wait for Gemini's reply.
3. Keep chatting. Earlier messages are remembered during the session.

### 🖼️ Ask about an image

1. Use **Optional: upload an image** to pick a PNG, JPG, JPEG or WebP file.
2. A preview appears with "Image ready for Gemini".
3. Type your question about the image and press Enter.
4. When you're done with the image, remove it with the **x** next to the file name, otherwise it will be sent with your next message too.

### 🧹 Start fresh

Click **Clear conversation** in the sidebar to reset the chat.

---

## 💬 Example Prompts

| Type | Try asking |
|---|---|
| 📝 Text | *"Explain what an API is in simple words."* |
| 📝 Text | *"Give me a 3-day study plan for learning SQL."* |
| 🖼️ Image | *"Describe what you see in this picture."* |
| 🖼️ Image | *"What text is written on this sign?"* |
| 🖼️ Image | *"Is this chart showing growth or decline?"* |
| 🔁 Follow-up | *"Explain that more simply."* |

---

## ⚙️ Customising the Bot

Everything is controlled in `gemini_bot.py`, inside `get_gemini_response()`:

| Setting | Where | What it does |
|---|---|---|
| **Model** | `model="gemini-flash-lite-latest"` | Which Gemini model answers. Change it to another available Gemini model. |
| **Personality** | `system_instruction=...` | How the assistant behaves and speaks. |
| **Creativity** | `temperature=0.7` | Lower (0.0 to 0.3) gives focused answers, higher gives more varied ones. |
| **Answer length** | `max_output_tokens=2048` | Maximum length of a reply. |

If you change the model name, also update the text in the sidebar of `app.py` so it stays accurate.

---

## 🧪 Quick Command-Line Test

You can test the text chatbot without Streamlit:

```bash
python gemini_bot.py
```

Type a question when prompted and the reply prints in the terminal. This is a handy way to check that your API key works.

---

## 🧯 Troubleshooting

| Problem | Fix |
|---|---|
| `GEMINI_API_KEY was not found` | Create the `.env` file in the same folder as `gemini_bot.py` and restart the app. |
| Key still not found on Windows | Check the file isn't saved as `.env.txt`. Turn on "File name extensions" in File Explorer. |
| `ModuleNotFoundError` | Activate your virtual environment and run `pip install -r requirements.txt`. |
| `API key not valid` error | Copy a fresh key from Google AI Studio and check for extra spaces. |
| Model not found error | The model name may have changed. Update `model=` in `gemini_bot.py` to a currently available Gemini model. |
| Quota or rate-limit error | Wait a minute and retry, or check your usage limits in Google AI Studio. |
| "Gemini did not return text" | Rephrase the prompt. Some requests are blocked or return no text. |
| `streamlit` not recognised | Use `python -m streamlit run app.py`. |
| Warning about `use_container_width` | Newer Streamlit versions deprecate it. It's only a warning, but you can replace it with `width="stretch"`. |

### Keep your key private (`.gitignore`)

Create a `.gitignore` file containing:

```text
.venv/
__pycache__/
*.pyc
.env
```

---

## ⚠️ Limitations

- 🖼️ **Images aren't remembered across turns.** Only the text of earlier messages is sent as history. The image is attached to a message only while it's uploaded, so Gemini may not recall an image once you remove it.
- 📎 **The image is re-sent with every message** while it stays in the uploader, which uses more of your quota.
- 💾 Chat history lives in the browser session and disappears when you refresh or close the tab.
- 🌐 An internet connection and a valid API key are required.
- 🔄 If a request fails, your message stays in the chat without a reply, and you can simply send it again.
- 🧠 Like all AI models, Gemini can make mistakes. Double-check important information.

---

## 🗺️ Ideas for Improvement

- [ ] Keep images in the conversation history so follow-up questions work after the upload is removed
- [ ] Stream the reply word by word for a faster feel
- [ ] Let users choose the model and temperature from the sidebar
- [ ] Add PDF and document upload
- [ ] Add a button to download the conversation
- [ ] Add voice input
- [ ] Deploy on Streamlit Community Cloud (store the API key as a Streamlit secret)

---

## 📄 License

No license is currently specified. Add a `LICENSE` file (for example MIT) before sharing or redistributing the project.

---

<div align="center">

**Built with Streamlit 🎈 · Powered by Google Gemini ✨ · Ask anything, show anything 🖼️**

⭐ If this project helped you, consider giving it a star!

</div>
