# AI Personal Assistant & Email Summarizer

A lightweight web application built with Flask and the Groq API. This application serves as a personal AI assistant that can answer general questions and summarize long emails. It features a modern, asynchronous frontend to ensure a seamless, no-reload user experience.

## Features
*   **Ask Anything:** Chat with a powerful large language model.
*   **Email Summarization:** Instantly condense long emails into concise 2-3 sentence summaries.
*   **Seamless UI:** Uses JavaScript's Fetch API to communicate with the backend silently, meaning the page never reloads or interrupts the user while processing.

## Tech Stack
*   **Backend:** Python, Flask
*   **Frontend:** HTML5, CSS3, Vanilla JavaScript
*   **AI Integration:** Groq API (`openai/gpt-oss-120b` model)

## Project Structure
```text
ai-flask-assistant/
├── main.py                 # Main Flask server and API routes
├── .env                   # Environment variables (API Key)
├── static/
│   └── style.css          # Frontend styling
└── templates/
    └── index.html         # Frontend HTML and asynchronous JavaScript
Setup and Installation
1. Clone the repository

Bash
git clone [https://github.com/yourusername/your-repo-name.git](https://github.com/yourusername/your-repo-name.git)
cd your-repo-name

2. Create a Virtual Environment (Recommended)

Bash
python -m venv venv
# On Mac/Linux:
source venv/bin/activate  
# On Windows:
venv\Scripts\activate

3. Install Dependencies

Bash
pip install flask python-dotenv groq

4. Set up Environment Variables
Create a .env file in the root directory and add your Groq API key. (Note: The .env file is git-ignored and should not be uploaded to the repository).

Code snippet
GROQ_API_KEY=your_actual_api_key_here

5. Run the Application

Bash
python main.py
Open your web browser and navigate to http://127.0.0.1:5000/.


---

To make this fully complete, you should also generate a `requirements.txt` file before pushing. This file tells anyone who clones your repo exactly which Python packages they need to install. 

<FollowUp label="Want to generate the requirements.txt file?" query="How do I generate a requirements.txt file for my Flask project so I can include it in my GitHub repository?"/>