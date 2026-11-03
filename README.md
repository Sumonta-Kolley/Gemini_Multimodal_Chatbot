# 🤖 Gemini Multimodal Chatbot

A powerful, beginner-friendly Python chatbot powered by the official **Google Gen AI SDK** and **Streamlit**. This application seamlessly handles both text-based conversations and image analysis using the `gemini-3.8-flash` model.

![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.30+-red.svg)
![Gemini](https://img.shields.io/badge/Gemini-3.8_Flash-orange.svg)

---

## ✨ Features

- **Text Chat:** Have natural, context-aware conversations. The bot remembers previous turns in the current session.
- **Image Analysis (Multimodal):** Upload an image (PNG, JPG, WEBP) and ask questions about it. The bot will analyze the image alongside your prompt.
- **Clean UI:** A modern, responsive web interface built with Streamlit.
- **Beginner-Friendly Backend:** The core logic is built entirely with straightforward Python functions—no complex classes or object-oriented architecture required.
- **Secure Configuration:** Uses `.env` files to keep your API keys safe and out of version control.

---

## 📁 Project Structure

```text
gemini_multimodal_chatbot/
├── app.py                 # The Streamlit frontend interface
├── gemini_bot.py          # Backend logic & Gemini API functions
├── requirements.txt       # Python package dependencies
├── .env.example           # Template for your environment variables
├── .gitignore             # Git ignore rules (protects your secrets!)
└── README.md              # You are here
```

---

## 🚀 Getting Started

Follow these steps to get the chatbot running on your local machine.

### 1. Prerequisites
- Python 3.11 or newer installed on your system.
- A free Gemini API key from [Google AI Studio](https://aistudio.google.com/app/apikey).
- (Optional but recommended) `uv` installed for fast virtual environment management.

### 2. Installation

Open your terminal and clone or download this repository, then navigate into the project folder:

```bash
# Create a virtual environment using uv (or standard venv)
uv venv
# or: python -m venv .venv

# Activate the environment (Windows)
.venv\Scripts\activate
# Activate the environment (Mac/Linux)
# source .venv/bin/activate

# Install the required packages
uv pip install -r requirements.txt
# or: pip install -r requirements.txt
```

### 3. Configuration

1. Locate the `.env.example` file in the root directory.
2. Duplicate it and rename the copy to exactly `.env`.
3. Open `.env` in a text editor and add your API key without quotes or spaces:

```env
GEMINI_API_KEY=AIzaSyYourActualKeyGoesHere...
```
> ⚠️ **Important:** Never commit your `.env` file to GitHub! It is already included in the `.gitignore`.

---

## 💻 Running the Application

### Test the Backend (CLI)
To verify your API key is working, you can run a quick command-line test:
```bash
python gemini_bot.py
```

### Launch the Web Interface (Streamlit)
To start the full graphical interface, run:
```bash
streamlit run app.py
```
The application will automatically open in your default web browser, usually at `http://localhost:8501`.

---

## 🛠️ How It Works Under the Hood

1. **`app.py`:** Collects your text and/or image input via the Streamlit UI and manages the session state (chat history).
2. **`gemini_bot.py`:**
   - Loads your API key securely using `python-dotenv`.
   - Creates a client using the `google-genai` SDK.
   - Packages your chat history and current prompt into structured Gemini Content objects.
   - If an image is uploaded, it converts it to JPEG format in memory and attaches it to the request.
   - Streams the prompt to the `gemini-3.8-flash` model and returns the response.

---

## 🐛 Common Troubleshooting

*   **`ValueError: GEMINI_API_KEY was not found`**: 
    *   Ensure your file is named exactly `.env` (not `.env.txt`). 
    *   Ensure the variable name inside the file is spelled exactly `GEMINI_API_KEY` (Not `GOOGLE_API_KEY`).
    *   Make sure you have saved the `.env` file in your editor after modifying it.
*   **`ModuleNotFoundError`**: Ensure you have activated your virtual environment before running the app or installing requirements. Look for `(.venv)` in your terminal prompt.
*   **Command `python run app.py` fails**: The correct command to start the web app is `streamlit run app.py`.

---

## 📚 Official Documentation Reference
- [Google Gen AI Python SDK](https://googleapis.github.io/python-genai/)
- [Streamlit Documentation](https://docs.streamlit.io/)
- [Get a Gemini API Key](https://aistudio.google.com/app/apikey)
